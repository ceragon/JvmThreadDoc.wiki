# 并发标记

## 启动标记循环

下面是启动标记循环的唯一方法，且该方法会在 [VM Thread](g1-VM_Thread) 中执行，标记标记循环启动之后，唤醒 [G1 Main Marker](g1-G1_Main_Marker) 线程,
之后的标记循环的流程管理由 **G1 Main Marker** 线程负责。

1. 启动循环的直接方法

```c++
void G1CollectedHeap::do_concurrent_mark() {
    MutexLockerEx x(CGC_lock, Mutex::_no_safepoint_check_flag);
    // 只要标记循环没有处于执行中，就为真
    if (!_cm_thread->in_progress()) {
        // 设置标记循环启动
        _cm_thread->set_started();
        // 唤醒 G1 Main Marker 线程，起来干活
        CGC_lock->notify();
    }
}
```

2. 下面的方法是调用 do_concurrent_mark() 的唯一方法

```c++
bool G1CollectedHeap::do_collection_pause_at_safepoint(double target_pause_time_ms) {
    // 此方法是 G1 执行 GC 转移的唯一方法，且在 STW 期间运行
    // 本次 GC 是否应该启动并发标记
    bool should_start_conc_mark = collector_state()->in_initial_mark_gc();
    if (should_start_conc_mark) {
        // 尝试启动标记循环
        do_concurrent_mark();
    }
}
```

3. 下面的方法是唯一把 in_initial_mark_gc() 标记为 true 的方法

```c++
void G1Policy::initiate_conc_mark() {
    collector_state()->set_in_initial_mark_gc(true);
    collector_state()->set_initiate_conc_mark_if_possible(false);
}
```

4. 下面的方法是在决定这次是否是一个附带并发标记初始化的 GC 流程，也是唯一调用了 initiate_conc_mark() 的方法。
    1. 在这部分只是展示一下启动的调用链，具体的解析在下面的内容

```c++
void G1Policy::decide_on_conc_mark_initiation() {
    // _initiate_conc_mark_if_possible 这个值必须为 true
    if (collector_state()->initiate_conc_mark_if_possible()) {
        if (!about_to_start_mixed_phase() && collector_state()->in_young_only_phase()) {
            // 首先不能在 Mix GC 中执行初始标记，其次这次 GC 必须是完全Young GC
            initiate_conc_mark();
        } else if (_g1h->is_user_requested_concurrent_full_gc(_g1h->gc_cause())) {
            // 如果是主动触发的 Full GC，也会触发标记
            initiate_conc_mark();
        }
    }
}
```

5. 接着查看 decide_on_conc_mark_initiation() 的调用方，该方法是 GC 转移的主体方法

```c++
bool G1CollectedHeap::do_collection_pause_at_safepoint(double target_pause_time_ms) {
    if (!_cm_thread->should_terminate()) {
        // _cm_thread 对应的是 G1 Main Marker 线程，只要该线程没有被 stop，就会进来
        g1_policy()->decide_on_conc_mark_initiation();
    }
}
```

6. 再次追踪调用链，查到两个方法
    1. Young Gc、Mix GC、的 GC 方法. [GC Pause 触发流程](g1-mark-GC_Pause.md)
    2. Meta Space 的 GC 方法. [元空间 GC 触发流程](g1-mark-Meta_Space_GC.md)
    


##  dd



