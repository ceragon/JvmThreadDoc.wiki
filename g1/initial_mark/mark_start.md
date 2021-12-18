# 并发标记

## 启动条件

简要概述就是，在老年代分配一个对象后，若老年代的空间占用超过了阈值就会满足触发并发标记的必要条件.

```c++

bool G1Policy::need_to_start_conc_mark(const char* source, size_t alloc_word_size) {
    // 此方法的解释在下面
    if (about_to_start_mixed_phase()) {
        // 不满足执行条件
        return false;
    }
    // 触发并发标记的阈值，在G1UseAdaptiveIHOP == false的情况下，该值是当前已分配region空间的45%
    // 在 G1UseAdaptiveIHOP == false 的情况下, 默认是 InitiatingHeapOccupancyPercent = 45 这个值
    // 在 G1UseAdaptiveIHOP == true 的情况下(默认是true), 会通过预测算法计算出一个值
    size_t marking_initiating_used_threshold = _ihop_control->get_conc_mark_start_threshold();
    // 可以视为老年代的当前占用大小，单位字节
    size_t cur_used_bytes = _g1h->non_young_capacity_bytes();
    // 本方法被调用，是因为在老年代分配了一个新对象，
    // 对象的大小是 alloc_word_size (单位word), 64位jvm的HeapWordSize=8，32位jvm的HeapWordSize=4
    // alloc_byte_size 就是新对象的字节数
    size_t alloc_byte_size = alloc_word_size * HeapWordSize;
    size_t marking_request_bytes = cur_used_bytes + alloc_byte_size;

    bool result = false;
    if (marking_request_bytes > marking_initiating_used_threshold) {
        // 当前计算出来的老年代占用空间 达到了并发标记触发的阈值
        // 只要当前不是 Mix Gc、Full Gc、下次就是Mix Gc三种状态就返回 true
        result = collector_state()->in_young_only_phase() && !collector_state()->in_young_gc_before_mixed();
    }

    return result;
}

bool G1Policy::about_to_start_mixed_phase() const {
    // 条件1：[G1 Main Marker] 这个线程当前不处于 Idle 状态，附录中提供了全部的三个状态
    // 条件2：当前处在下一次GC会执行MixGC之前的阶段
    // 满足任意条件返回 true
    return _g1h->concurrent_mark()->cm_thread()->during_cycle() || collector_state()->in_young_gc_before_mixed();
}
```

## 触发启动条件
### 直接启动

在 GC 启动后，如果满足了并发标记的启动条件，在 STW 结束之前会启动标记循环，并完成初始标记阶段

### 间接启动

- 在用户线程尝试创建大对象的时候，如果满足了并发标记的启动条件，会直接调用 GC，间接启动标记循环
- 在每次 GC 结束时，也会进行启动条件检查，如果满足则会在下次 GC 时触发标记循环

## 大对象触发标记流程 (间接启动)

由于大对象会直接在老年代分配，所以也会触发 need_to_start_conc_mark() 的判定，满足条件之后异步尝试启动并发标记。

### 大对象的定义

大对象的阈值是单个region大小的一半，举例来说64位下region最小值是8Mb，所以超过4Mb就是大对象

```c++
static bool is_humongous(size_t word_size) {
    // 判断是否是一个大对象，通过下面的构造函数，可以看到_humongous_object_threshold_in_words的赋值代码
    return word_size > _humongous_object_threshold_in_words;
}
G1CollectedHeap::G1CollectedHeap(G1CollectorPolicy* collector_policy){
    // 大对象阈值的赋值，需要注意的是这里的 HeapRegion::GrainWords 单位是 word，在64位下，1 word = 8字节
    _humongous_object_threshold_in_words = humongous_threshold_for(HeapRegion::GrainWords);
}
static size_t humongous_threshold_for(size_t region_size) {
    // 结合上面的传参，可知这里 region_size 的单位是 word
    // region空间是 1Mb ~ 32 Mb 之间，64位下换算成word 是 131072 word ~ 4194304 word
    // 阈值是 region_size 的一半，也就是 
    return (region_size / 2);
}
```

### 流程分析

1. 大对象分配逻辑

```c++
HeapWord* G1CollectedHeap::attempt_allocation_humongous(size_t word_size) {
    // 省略代码
    if (g1_policy()->need_to_start_conc_mark("concurrent humongous allocation", word_size)) {
        // 如果满足条件就会执行 GC 方法
        collect(GCCause::_g1_humongous_allocation);
    }
    // 省略代码
}
```

2. 可以看到满足并发标记条件之后，会直接调用收集逻辑

```c++

void G1CollectedHeap::collect(GCCause::Cause cause) {
    if (should_do_concurrent_full_gc(cause)) {
        // 查看 should_do_concurrent_full_gc 方法的内容，结合上下文可知这里一定会进来
        VM_G1CollectForAllocation op(0,     /* word_size */
                                   gc_count_before,
                                   cause,
                                   true,  /* should_initiate_conc_mark */
                                   g1_policy()->max_pause_time_ms());
        VMThread::execute(&op);
    }
}

bool G1CollectedHeap::should_do_concurrent_full_gc(GCCause::Cause cause) {
    // 只要是 大对象分配，就会返回true
    switch (cause) {
        case GCCause::_gc_locker:               return GCLockerInvokesConcurrent;
        case GCCause::_g1_humongous_allocation: return true;
        default:                                return is_user_requested_concurrent_full_gc(cause);
    }
}
```

3. 对于这行代码 VMThread::execute(),可以参考 [VM Thread](g1-VM_Thread)。调用之后会异步在VM Thread中执行以下方法，且执行前会先 STW。 **方法内容较多，只摘取重点代码**

```c++
void VM_G1CollectForAllocation::doit() {
    // 根据上文的collect()方法，这里是true
    if (_should_initiate_conc_mark) {
        // 如果发现已经处于并发标记执行循环中了，就不执行了
        bool res = g1h->g1_policy()->force_initial_mark_if_outside_cycle(_gc_cause);
        if (!res) {
            return;
        }
    }
    // 在该方法内会尝试 STW，如果执行成功则执行并发标记的初始标记阶段
    _pause_succeeded = g1h->do_collection_pause_at_safepoint(_target_pause_time_ms);
    // 如果在上面的方法里调用过 set_in_initial_mark_gc(true)，这里就是 true
    if (collector_state()->in_initial_mark_gc()) {
        // 启动标记循环中的初始标记阶段
        concurrent_mark()->pre_initial_mark();
    }
}
```

4. do_collection_pause_at_safepoint 方法内容如下，其中涉及到了 [G1ConcurrentMarkThread](g1-G1_Conc)
```c++
bool G1CollectedHeap::do_collection_pause_at_safepoint(double target_pause_time_ms) {
    // _cm_thread 是 G1ConcurrentMarkThread 类的对象，只要 g1 的并发标记线程不终止就能进入 if 
    if (!_cm_thread->should_terminate()) {
        // 决定一下是否执行标记循环的初始标记
        g1_policy()->decide_on_conc_mark_initiation();
    }
}
```

5. decide_on_conc_mark_initiation 方法内容如下
```c++
void G1Policy::decide_on_conc_mark_initiation() {
    // initiate_conc_mark_if_possible() 对应的赋值为 true 的方法是 force_initial_mark_if_outside_cycle()，
    // 该方法在步骤 3 中被调用过了，所以这里一定是 true
    if (collector_state()->initiate_conc_mark_if_possible()) {
        // 这两个条件在启动条件那里都介绍过了，这里的意思就是只要本次 GC 只是 youngGC，且下一次 GC 不是 Mixed GC 就是 true
        if (!about_to_start_mixed_phase() && collector_state()->in_young_only_phase()) {
            initiate_conc_mark();
        }
    }
}
void G1Policy::initiate_conc_mark() {
    // 标记本次需要执行初始标记
    collector_state()->set_in_initial_mark_gc(true);
    collector_state()->set_initiate_conc_mark_if_possible(false);
}
```

6. 然后再回看**步骤3**中的方法，可以看到只要上面的 decide_on_conc_mark_initiation() 方法成功调用 initiate_conc_mark() 方法，则初始标记一定会执行
```c++
void VM_G1CollectForAllocation::doit() {
    _pause_succeeded = g1h->do_collection_pause_at_safepoint(_target_pause_time_ms);
    if (collector_state()->in_initial_mark_gc()) {
        // 启动标记循环中的初始标记阶段
        concurrent_mark()->pre_initial_mark();
    }
}
```

## GC 触发标记流程 (直接触发)

触发 GC 的方式不在本篇中介绍，这里只展示 GC 触发后的情形，且限于篇幅只介绍其中一种流程。

### 触发方法

```c++
HeapWord* G1CollectedHeap::attempt_allocation_at_safepoint(size_t word_size, bool expect_null_mutator_alloc_region) {
    if (g1_policy()->need_to_start_conc_mark("STW humongous allocation")) {
        collector_state()->set_initiate_conc_mark_if_possible(true);
    }
}
```

### 流程分析

1. 首先查看再什么情况下会调用上面的 maybe_start_marking() 方法
```c++
void G1Policy::record_collection_pause_end(double pause_time_ms, size_t cards_scanned, size_t heap_used_bytes_before_gc) {
    bool this_pause_included_initial_mark = false;
    // 获取一下是否已经被标记为启动标记循环了
    // 这个in_initial_mark_gc() 方法对应的是 set_in_initial_mark_gc(true)
    // set_in_initial_mark_gc() 这个方法在大对象流程分析的第5步遇到过
    this_pause_included_initial_mark = collector_state()->in_initial_mark_gc();
    if (this_pause_included_initial_mark) {
        // 省略    
    } else {
        // 尝试设置启动标记循环的标志
        maybe_start_marking();
    }
}
```
2. 上面的方法会在收集暂停快结束的调用，具体位置如下：
```c++
bool G1CollectedHeap::do_collection_pause_at_safepoint(double target_pause_time_ms) {
    // 在此步骤调用上面的方法
    g1_policy()->record_collection_pause_end(pause_time_ms, total_cards_scanned, heap_used_bytes_before_gc);
    // ————————这行代码在大对象分配流程的第4步出现过————————
    if (!_cm_thread->should_terminate()) {
        g1_policy()->decide_on_conc_mark_initiation();
    }
    // ——————————————————————————————————————————————
}
```

## 附录

### G1 Main Marker 的状态

```c++
enum State {
    Idle,
    // 被其他线程标记为可以启动状态
    Started,
    // 自己标记为 执行中 状态
    InProgress
};
```