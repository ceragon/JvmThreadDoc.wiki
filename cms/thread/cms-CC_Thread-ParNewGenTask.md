# ParNewGenTask
```c++
// parNewGeneration.cpp
void ParNewGeneration::collect(bool   full,
        bool   clear_all_soft_refs,
        size_t size,
        bool   is_tlab) {    
    ParNewGenTask tsk(this, _old_gen, reserved().end(), &thread_state_set, &srs);
    workers->run_task(&tsk);
}
```

```c++
// genCollectedHeap.cpp
void GenCollectedHeap::collect_generation(Generation* gen, bool full, size_t size,
            bool is_tlab, bool run_verification, bool clear_soft_refs,
            bool restore_marks_for_biased_locking) {
    gen->collect(full, clear_soft_refs, size, is_tlab);
}
```

```c++
void GenCollectedHeap::do_collection(bool           full,
                bool           clear_all_soft_refs,
                size_t         size,
                bool           is_tlab,
                GenerationType max_generation) {
    if (do_young_collection) {
        collect_generation(_young_gen, full, size, is_tlab, run_verification && VerifyGCLevel <= 0, do_clear_all_soft_refs,false);
    }
    if (max_generation == OldGen && _old_gen->should_collect(full, size, is_tlab)) {
        if (do_young_collection) {
            collect_generation(_old_gen, full, size, is_tlab, run_verification && VerifyGCLevel <= 1, do_clear_all_soft_refs, true);
        }else {
            collect_generation(_old_gen, full, size, is_tlab, run_verification && VerifyGCLevel <= 1, do_clear_all_soft_refs, true);
        }
    }
}
```

一共被三个地方调用
1. CMSCollector::checkpointRootsFinal
2. GenCollectedHeap::do_full_collection( bool , GenerationType )
3. GenCollectedHeap::satisfy_failed_allocation

## CMSCollector::checkpointRootsFinal
   会在最终标记阶段被调用，所以执行顺序是 CMS Main Thread -> VM Thread -> GC Thread
## GenCollectedHeap::do_full_collection
   一共会被三个位置调用
1. VM_GenCollectFullConcurrent::doit
2. GenCollectedHeap::do_full_collection ( bool )
3. VM_GenCollectFull::doit
## VM_GenCollectFullConcurrent::doit
```c++
// vmCMSOperations.cpp
void VM_GenCollectFullConcurrent::doit() {
   CMSHeap* heap = CMSHeap::heap();
   if (_gc_count_before == heap->total_collections()) {
      heap->do_full_collection(heap->must_clear_all_soft_refs(), GenCollectedHeap::YoungGen);
   }
}
```
```c++
void CMSHeap::collect_mostly_concurrent(GCCause::Cause cause) {
   VM_GenCollectFullConcurrent op(gc_count_before, full_gc_count_before, cause);
   VMThread::execute(&op);
}
void CMSHeap::collect(GCCause::Cause cause) {
   if (should_do_concurrent_full_gc(cause)) {
      collect_mostly_concurrent(cause);
   } else {
      GenCollectedHeap::collect(cause);
   }
}
```

结论：
1. 在当前的调用路径下，ParNewGenTask 的执行过程是 未知 -> VM Thread -> GC Thread
2. 未知的原因是，CMSHeap::collect 的调用栈多而且深，暂不深入研究，姑且理解为是会被任意线程调用。

## GenCollectedHeap::do_full_collection ( bool )
```c++
// genCollectedHeap.cpp
void GenCollectedHeap::do_full_collection(bool clear_all_soft_refs) {
   do_full_collection(clear_all_soft_refs, OldGen);
}
```

```c++
// collectedHeap.cpp
void CollectedHeap::collect_as_vm_thread(GCCause::Cause cause) {
   switch (cause) {
      case GCCause::_heap_inspection:
      case GCCause::_heap_dump:
      case GCCause::_metadata_GC_threshold : {
         HandleMark hm;
         do_full_collection(false);        // don't clear all soft refs
         break;
      }
      case GCCause::_metadata_GC_clear_soft_refs: {
         HandleMark hm;
         do_full_collection(true);         // do clear all soft refs
         break;
      }
   }
}
```

collect_as_vm_thread 的 调用方一共有3个