# 完全 Young GC 的触发条件

## Young GC 的调用代码

1. 调用的方式为构造 VM_G1CollectForAllocation 类，且 gc_cause 一般为 _g1_inc_collection_pause

```c++
class VM_G1CollectForAllocation: public VM_CollectForAllocation {
    public:
  VM_G1CollectForAllocation(size_t         word_size,
                            uint           gc_count_before,
                            GCCause::Cause gc_cause,
                            bool           should_initiate_conc_mark,
                            double         target_pause_time_ms);
};
```

2. 反查使用 _g1_inc_collection_pause 的使用，得到如下代码

```c++
HeapWord* G1CollectedHeap::attempt_allocation_slow(size_t word_size) {
    if (should_try_gc) {
      bool succeeded;
      result = do_collection_pause(word_size, gc_count_before, &succeeded,
                                   GCCause::_g1_inc_collection_pause);
    }
}
```

3. 而上面的 do_collection_pause 方法内容如下，由此可得 attempt_allocation_slow() 是造成 Young GC 的主要原因

```c++
HeapWord* G1CollectedHeap::do_collection_pause(size_t word_size,
                                               uint gc_count_before,
                                               bool* succeeded,
                                               GCCause::Cause gc_cause) {
    VM_G1CollectForAllocation op(word_size,
                               gc_count_before,
                               gc_cause,
                               false, /* should_initiate_conc_mark */
                               g1_policy()->max_pause_time_ms());
    VMThread::execute(&op);
}
```

## 触发条件

### should_try_gc

1. 在上述的步骤2中，有一个条件是 should_try_gc，只有真的时候才会调用 GC

```c++
HeapWord* G1CollectedHeap::attempt_allocation_slow(size_t word_size) {
    for (uint try_count = 1, gclocker_retry_count = 0; /* we'll return */; try_count += 1) {
        bool should_try_gc;
        {
          should_try_gc = !GCLocker::needs_gc();
        }

        if (should_try_gc) {
          bool succeeded;
          result = do_collection_pause(word_size, gc_count_before, &succeeded,
                                       GCCause::_g1_inc_collection_pause);
        } 
    }
}
```

2. 由上面的代码可知，设置 should_try_gc 的是 needs_gc 方法的返回值

```c++
static bool needs_gc(){ 
    return _needs_gc;                        
}
```

3. 接下来就是查找 needs_gc 赋值为 false 的地方
```c++
void GCLocker::jni_unlock(JavaThread* thread) {
    
}
```

