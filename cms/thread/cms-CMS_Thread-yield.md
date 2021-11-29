# 中断原因
调用yield()方法可使任务中断，会在如下位置调用:
1. CMSConcMarkingTask::do_work_steal
2. ParConcMarkingClosure::do_yield_check
3. ParMarkFromRootsClosure::do_yield_work
4. CMSConcMarkingTerminator::yield

以上方法有个共性，调用时会进行以下条件判定，通过后便会yield
```c++
bool should_yield() {
    return ConcurrentMarkSweepThread::should_yield() && !_collector->foregroundGCIsActive();
}
```

## 第一个条件
对应的是 ConcurrentMarkSweepThread::should_yield()
```c++
// concurrentMarkSweepThread.hpp
class ConcurrentMarkSweepThread: public ConcurrentGCThread {
    static volatile jint _pending_yields;
    static void increment_pending_yields()   {
        Atomic::inc(&_pending_yields);
    }
    static void decrement_pending_yields()   {
        Atomic::dec(&_pending_yields);
    }
    static bool should_yield()   { return _pending_yields > 0; }
}
```

调用increment_pending_yields方法的地方应该就是中断的原因
```c++
// concurrentMarkSweepThread.hpp
class CMSSynchronousYieldRequest: public StackObj {
    public:
    CMSSynchronousYieldRequest() {
        ConcurrentMarkSweepThread::increment_pending_yields();
    }
    ~CMSSynchronousYieldRequest() {
        ConcurrentMarkSweepThread::decrement_pending_yields();
    }
}
```

一共有三处
1. ConcurrentMarkSweepGeneration::allocate
2. ConcurrentMarkSweepGeneration::expand_and_allocate
3. ConcurrentMarkSweepThread::synchronize
### 原因一
猜测：并发标记期间，任何在老年代分配内存的行为，会在分配开始到分配结束这段时间满足线程中断的一个必要条件。
> 因为线程的中断是一个自检查行为，即使满足了中断条件，但没有到检查点也不会中断
```c++
// concurrentMarkSweepGeneration.cpp
HeapWord* ConcurrentMarkSweepGeneration::allocate(size_t size, bool tlab) {
   CMSSynchronousYieldRequest yr;
}
```

