# 启动G1并发标记的流程

## 启动条件

简要概述就是，当老年代的空间占用超过阈值之后就会满足触发并发标记的必要条件，如果当前不是正在并发标记或者上一次并发标记的结果触发了MixGC

```c++
bool G1Policy::about_to_start_mixed_phase() const {
    // 条件1：[G1 Main Marker] 这个线程当前不处于 Idle 状态，附录中提供了全部的三个状态
    // 条件2：当前处在下一次GC会执行MixGC之前的阶段
    // 满足任意条件返回 true
    return _g1h->concurrent_mark()->cm_thread()->during_cycle() || collector_state()->in_young_gc_before_mixed();
}
bool G1Policy::need_to_start_conc_mark(const char* source, size_t alloc_word_size) {
    if (about_to_start_mixed_phase()) {
        // 不满足执行条件
        return false;
    }
    // 触发并发标记的阈值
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
```

# 完整流程
通过查阅Jdk源码，得到以下4个流程会执行 **是否需要开始并发标记** 这个方法
1. young gc 

# 附录

## G1 Main Marker 的状态

```c++
enum State {
    Idle,
    // 被其他线程标记为可以启动状态
    Started,
    // 自己标记为 执行中 状态
    InProgress
};
```