# CMS Main Thread
## 创建过程
```c++
// concurrentMarkSweepThread.cpp
ConcurrentMarkSweepThread::ConcurrentMarkSweepThread(CMSCollector* collector)
        : ConcurrentGCThread() {
    set_name("CMS Main Thread");
    create_and_start(UseCriticalCMSThreadPriority ? CriticalPriority : NearMaxPriority);
}
void ConcurrentGCThread::create_and_start(ThreadPriority prio) {
    if (os::create_thread(this, os::cgc_thread)) {
        os::set_priority(this, prio);
        if (!_should_terminate) {
            os::start_thread(this);
        }
    }
}
```
## run方法
```c++
void ConcurrentGCThread::run() {
    initialize_in_thread();
    wait_for_universe_init();
    run_service();
    terminate();
}
```
```c++
// concurrentMarkSweepThread.cpp
void ConcurrentMarkSweepThread::run_service() {
    if (BindCMSThreadToCPU && !os::bind_to_processor(CPUForCMSThread)) {
        log_warning(gc)("Couldn't bind CMS thread to processor " UINTX_FORMAT, CPUForCMSThread);
    }
    while (!should_terminate()) {
        sleepBeforeNextCycle();
        if (should_terminate()) break;
        GCIdMark gc_id_mark;
        GCCause::Cause cause = _collector->_full_gc_requested ?
        _collector->_full_gc_cause : GCCause::_cms_concurrent_mark;
        _collector->collect_in_background(cause);
    }
}
```

## 任务列表
### collect_in_background
用于CMS垃圾回收的流程控制，或者状态切换。各个状态的核心方法整理如下：

```c++
void CMSCollector::collect_in_background(GCCause::Cause cause) {
    switch (_collectorState) {
      case InitialMarking:
        ReleaseForegroundGC x(this);
        stats().record_cms_begin();
        VM_CMS_Initial_Mark initial_mark_op(this);
        VMThread::execute(&initial_mark_op);
        break;
      case Marking:
        markFromRoots()
        break;
      case Precleaning:
        preclean();
        break;
      case AbortablePreclean:
        abortable_preclean();
        break;
      case FinalMarking:
        ReleaseForegroundGC x(this);
        VM_CMS_Final_Remark final_remark_op(this);
        VMThread::execute(&final_remark_op);
        break;
      case Sweeping:
        sweep();
      case Resizing: {
        {
          ReleaseForegroundGC x(this);   // unblock FG collection
          MutexLockerEx       y(Heap_lock, Mutex::_no_safepoint_check_flag);
          CMSTokenSync        z(true);   // not strictly needed.
          if (_collectorState == Resizing) {
            compute_new_size();
            save_heap_summary();
            _collectorState = Resetting;
          }
        }
        break;
      }
      case Resetting:
        reset_concurrent();
        MetaspaceGC::set_should_concurrent_collect(false);
        stats().record_cms_end();
        break;
      case Idling:
      default:
        ShouldNotReachHere();
        break;
    }
  }
}
```
