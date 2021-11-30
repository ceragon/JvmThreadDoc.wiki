# GC Thread
## 创建过程
1. 声明位于：CMSHeap::CMSHeap中
```c++
CMSHeap::CMSHeap(GenCollectorPolicy *policy) :
    GenCollectedHeap(policy,Generation::ParNew,Generation::ConcurrentMarkSweep,"ParNew:CMS"){
    _workers = new WorkGang("GC Thread", ParallelGCThreads,true,false);
    _workers->initialize_workers();
}
```

2. worker的初始化方法会执行创建线程的工作
```c++
// workgroup.cpp
void AbstractWorkGang::initialize_workers() {
    add_workers(true);
}
void AbstractWorkGang::add_workers(bool initializing) {
    add_workers(_active_workers, initializing);
}
void AbstractWorkGang::add_workers(uint active_workers, bool initializing) {
    _created_workers = WorkerManager::add_workers(this, active_workers, _total_workers,_created_workers,worker_type,initializing);
}
```

3. add_workers 就是创建并添加新的线程
```c++
// workerManger.hpp
template <class WorkerType>
static uint add_workers (WorkerType* holder,uint active_workers,uint total_workers,uint created_workers,os::ThreadType worker_type,bool initializing) {                     
    for (uint worker_id = start; worker_id < end; worker_id += 1) {
        WorkerThread* new_worker = holder->install_worker(worker_id);
        os::create_thread(new_worker, worker_type);
        os::start_thread(new_worker);
    }
}
```
4. 由于new_worker 就是创建的线程，该线程的构造委托给了holder的install_worker方法，可以看到创建的线程类是GangWorker
```c++
AbstractGangWorker* AbstractWorkGang::install_worker(uint worker_id) {
  AbstractGangWorker* new_worker = allocate_worker(worker_id);
  set_thread(worker_id, new_worker);
  return new_worker;
}
AbstractGangWorker* WorkGang::allocate_worker(uint worker_id) {
  return new GangWorker(this, worker_id);
}
```
## run方法
线程启动后要执行的第一个方法就是run方法，GangWorker的run方法内容如下：
```c++
//workgroup.cpp
void AbstractGangWorker::run() {
  initialize();
  loop();
}
void GangWorker::loop() {
  while (true) {
    WorkData data = wait_for_task();
    run_task(data);
    signal_task_done();
  }
}
WorkData GangWorker::wait_for_task() {
    return gang()->dispatcher()->worker_wait_for_task();
}
WorkData worker_wait_for_task() {
    return WorkData(_task, worker_id);
}
```

该线程池会等待新的任务对象WorkData，而WorkData对象的添加位于下面的方法
```c++

void WorkGang::run_task(AbstractGangTask* task) {
    run_task(task, active_workers());
}
void WorkGang::run_task(AbstractGangTask* task, uint num_workers) {
    _dispatcher->coordinator_execute_on_workers(task, num_workers);
}
void coordinator_execute_on_workers(AbstractGangTask* task, uint num_workers) {
    _task        = task;
}
```
## 任务列表
Task 的整理如下

|任务名称|分类|位置|备注|创建过程|
|---|---|---|---|---|
|PrintOnErrorClosure|常规||||
|GcThreadCountClosure|常规||||
|print_on|常规|AbstractWorkGang::print_worker_threads_on|||
|CMSParInitialMarkTask|CMS|CMSCollector::checkpointRootsInitialWork|初始标记任务| CMS Main -> VM -> GC|
|CMSParRemarkTask|CMS|CMSCollector::do_remark_parallel|重标记任务|CMS Main -> VM -> GC|
|CMSRefProcTaskProxy|CMS|CMSRefProcTaskExecutor::execute|CMS的引用处理任务|CMS Main -> VM -> GC|
|ParNewGenTask|ParNew|ParNewGeneration::collect|||
|ParNewRefProcTaskProxy|ParNew|ParNewRefProcTaskExecutor::execute|ParNew的引用处理任务||


CMSRefProcTaskProxy 和 ParNewRefProcTaskProxy 的子任务列表

|任务名称|位置|
|---|---|
|RefProcPhase3Task|ReferenceProcessor::process_final_keep_alive|
|RefProcSubPhasesWorkerTimeTracker|ReferenceProcessor::process_phantom_refs|
|RefProcPhase1Task|ReferenceProcessor::process_soft_ref_reconsider|
|RefProcPhase2Task|ReferenceProcessor::process_soft_weak_final_refs|

## CMSParInitialMarkTask
```c++
// concurrentMarkSweepGeneration.cpp
void CMSCollector::checkpointRootsInitialWork() {
    CMSParInitialMarkTask tsk(this, &srs, n_workers);
    workers->run_task(&tsk);
}
void CMSCollector::checkpointRootsInitial() {
    checkpointRootsInitialWork();
}
void CMSCollector::do_CMS_operation(CMS_op_type op, GCCause::Cause gc_cause) {
    switch (op) {
      case CMS_op_checkpointRootsInitial: {
        checkpointRootsInitial();
        break;
      }
      case CMS_op_checkpointRootsFinal: {
        checkpointRootsFinal();
        break;
      }
      default:
        fatal("No such CMS_op");
    }
}
```

```c++
void VM_CMS_Initial_Mark::doit() {
    _collector->do_CMS_operation(CMSCollector::CMS_op_checkpointRootsInitial, heap->gc_cause());
}
void VM_CMS_Final_Remark::doit() {
    _collector->do_CMS_operation(CMSCollector::CMS_op_checkpointRootsFinal, heap->gc_cause());
}
```
```c++
void CMSCollector::collect_in_background(GCCause::Cause cause) {
    switch (_collectorState) {
        case InitialMarking:  
            VM_CMS_Initial_Mark initial_mark_op(this);
            VMThread::execute(&initial_mark_op);
            break;
        case FinalMarking:
            VM_CMS_Final_Remark final_remark_op(this);
            VMThread::execute(&final_remark_op);
            break;
}
```

省略推导过程，该Task的创建顺序是 CMS Main Thread -> VM Thread -> GC Thread
## CMSParRemarkTask
与上面的task区别不大
## CMSRefProcTaskProxy
```c++
// concurrentMarkSweepGeneration.cpp
void CMSRefProcTaskExecutor::execute(ProcessTask& task, uint ergo_workers) {
    CMSRefProcTaskProxy rp_task(task, &_collector,
                                _collector.ref_processor_span(),
                                _collector.markBitMap(),
                                workers, _collector.task_queues());
    workers->run_task(&rp_task, workers->active_workers());
}
```
```c++
// referenceProcessor.cpp
void ReferenceProcessor::process_final_keep_alive(OopClosure* keep_alive,
                                                  VoidClosure* complete_gc,
                                                  AbstractRefProcTaskExecutor*  task_executor,
                                                  ReferenceProcessorPhaseTimes* phase_times) { 
    RefProcPhase3Task phase3(*this, phase_times);
    task_executor-> execute(phase3, num_queues());
}
ReferenceProcessorStats ReferenceProcessor::process_discovered_references(
  BoolObjectClosure*            is_alive,
  OopClosure*                   keep_alive,
  VoidClosure*                  complete_gc,
  AbstractRefProcTaskExecutor*  task_executor,
  ReferenceProcessorPhaseTimes* phase_times) {
  
    process_soft_ref_reconsider(is_alive, keep_alive, complete_gc, task_executor, phase_times);
    process_soft_weak_final_refs(is_alive, keep_alive, complete_gc, task_executor, phase_times);
    process_final_keep_alive(keep_alive, complete_gc, task_executor, phase_times);
    process_phantom_refs(is_alive, keep_alive, complete_gc, task_executor, phase_times);
}
```
```c++
// concurrentMarkSweepGeneration.cpp
void CMSCollector::refProcessingWork() {
    CMSRefProcTaskExecutor task_executor(*this);
    stats = rp->process_discovered_references(&_is_alive_closure,
                                      &cmsKeepAliveClosure,
                                      &cmsDrainMarkingStackClosure,
                                      &task_executor,
                                      &pt);
}
void CMSCollector::checkpointRootsFinalWork() {
    refProcessingWork();
}

void CMSCollector::checkpointRootsFinal() {
    checkpointRootsFinalWork();
}
```

省略推导过程，checkpointRootsFinal最终会被CMS Main Thread的 collect_background 调用，执行过程为  CMS Main Thread -> VM Thread -> GC Thread
## ParNewGenTask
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

void GenCollectedHeap::do_collection(bool           full,
                                     bool           clear_all_soft_refs,
                                     size_t         size,
                                     bool           is_tlab,
                                     GenerationType max_generation) {
    if (do_young_collection) {
        collect_generation(_young_gen, full, size, is_tlab, run_verification && VerifyGCLevel <= 0, do_clear_all_soft_refs,false);
    }
}
```

一共被三个地方调用
1. CMSCollector::checkpointRootsFinal
2. GenCollectedHeap::do_full_collection( bool , GenerationType )
3. GenCollectedHeap::satisfy_failed_allocation
其中调用线程总结如下：
1. checkpointRootsFinal 的执行顺序是 CMS Main Thread -> VM Thread -> GC Thread
2. do_full_collection 的执行有种，其中一种是：未知 Thread -> VM Thread -> GC Thread
3. satisfy_failed_allocation 待定

详细解析详见 [ParNewGenTask](cms-CC_Thread-ParNewGenTask)

## ParNewRefProcTaskProxy
```c++
// parNewGeneration.cpp
void ParNewRefProcTaskExecutor::execute(ProcessTask& task, uint ergo_workers) {
    ParNewRefProcTaskProxy rp_task(task, _young_gen, _old_gen, _young_gen.reserved().end(), _state_set);
    workers->run_task(&rp_task, workers->active_workers());
}
```
```c++
// referenceProcessor.cpp
void ReferenceProcessor::process_soft_ref_reconsider(BoolObjectClosure* is_alive,
                                                     OopClosure* keep_alive,
                                                     VoidClosure* complete_gc,
                                                     AbstractRefProcTaskExecutor* task_executor,
                                                     ReferenceProcessorPhaseTimes* phase_times) {
    RefProcPhase1Task phase1(*this, phase_times, _current_soft_ref_policy);
    task_executor->execute(phase1, num_queues());
}

ReferenceProcessorStats ReferenceProcessor::process_discovered_references(
                                  BoolObjectClosure*            is_alive,
                                  OopClosure*                   keep_alive,
                                  VoidClosure*                  complete_gc,
                                  AbstractRefProcTaskExecutor*  task_executor,
                                  ReferenceProcessorPhaseTimes* phase_times) {
    process_soft_ref_reconsider(is_alive, keep_alive, complete_gc, task_executor, phase_times);
}
```
```c++
// parNewGeneration.cpp
void ParNewGeneration::collect(bool   full,
                               bool   clear_all_soft_refs,
                               size_t size,
                               bool   is_tlab) {
    ParNewRefProcTaskExecutor task_executor(*this, *_old_gen, thread_state_set);
    stats = rp->process_discovered_references(&is_alive, &keep_alive,
                                          &evacuate_followers, &task_executor,
                                          &pt);
}
```
```c++
// genCollectedHeap.cpp
void GenCollectedHeap::collect_generation(Generation* gen, bool full, size_t size,
                                          bool is_tlab, bool run_verification, bool clear_soft_refs,
                                          bool restore_marks_for_biased_locking) {
    gen->collect(full, clear_soft_refs, size, is_tlab);
}

void GenCollectedHeap::do_collection(bool           full,
                                     bool           clear_all_soft_refs,
                                     size_t         size,
                                     bool           is_tlab,
                                     GenerationType max_generation) {
    bool complete = full && (max_generation == OldGen);
    // ScavengeBeforeFullGC 默认是 ture
    bool old_collects_young = complete && !ScavengeBeforeFullGC;
    bool do_young_collection = !old_collects_young && _young_gen->should_collect(full, size, is_tlab);
    if (do_young_collection) {
        collect_generation(_young_gen, full, size, is_tlab,
                           run_verification && VerifyGCLevel <= 0,
                           do_clear_all_soft_refs, false);
    }
}
```


