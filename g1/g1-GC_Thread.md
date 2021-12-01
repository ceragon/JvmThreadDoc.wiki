# GC Thread

## 声明

1. 声明位于g1CollectedHeap.cpp中

```c++
G1CollectedHeap::G1CollectedHeap(G1CollectorPolicy* collector_policy) :
  CollectedHeap(){
    _workers = new WorkGang("GC Thread", ParallelGCThreads,
                          /* are_GC_task_threads */true,
                          /* are_ConcurrentGC_threads */false);
    _workers->initialize_workers();
}
```

2. woker的初始化方法会执行创建线程的工作

```c++
void  AbstractWorkGang::initialize_workers() {
    add_workers(true);
}
void AbstractWorkGang::add_workers(bool initializing) {
    add_workers(_active_workers, initializing);
}
void AbstractWorkGang::add_workers(uint active_workers, bool initializing) {
    _created_workers = WorkerManager::add_workers(this, active_workers, _total_workers, _created_workers, worker_type, initializing);
}
```

3. add_workers 就是创建并添加新的线程

```c++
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

1. 线程启动后要执行的第一个方法就是run方法，GangWorker的run方法内容如下：

```c++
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

2. 该线程池会等待新的任务对象WorkData，该对象的构造依赖了_task。而_task对象的赋值位于下面的方法

```c++
void WorkGang::run_task(AbstractGangTask* task) {
    run_task(task, active_workers());
}
void WorkGang::run_task(AbstractGangTask* task, uint num_workers) {
    _dispatcher->coordinator_execute_on_workers(task, num_workers);
}
void coordinator_execute_on_workers(AbstractGangTask* task, uint num_workers) {
    _task = task;
}
```
## 任务列表

通过查找两个run_task()方法的引用，并且过滤掉非G1 GC涉及到的任务，整理了如下信息。以下的Task都会在GC Thread中被执行:

|任务名称|分类|位置|备注|解析|
|---|---|---|---|---|
|PrintOnErrorClosure|常规||||
|GcThreadCountClosure|常规||||
|print_on|常规|AbstractWorkGang::print_worker_threads_on|||
|G1PretouchTask|G1|G1PageBasedVirtualSpace::pretouch|||
|ParallelSPCleanupTask|未知|SafepointSynchronize::do_cleanup_tasks|重标记任务||
|G1ParallelCleaningTask|G1|G1CollectedHeap::complete_cleaning|CMS的引用处理任务||
|G1ParTask|G1|ParNewGeneration::collect|||
|G1FreeCollectionSetTask|G1|G1CollectedHeap::free_collection_set|||
|G1StringAndSymbolCleaningTask|G1|G1CollectedHeap::partial_cleaning|||
|G1STWRefProcTaskProxy|G1|G1STWRefProcTaskExecutor::execute|||
|G1RedirtyLoggedCardsTask|G1|G1CollectedHeap::redirty_logged_cards|||
|G1ParRemoveSelfForwardPtrsTask|G1|G1CollectedHeap::remove_self_forwarding_pointers|||
|ParRestoreTask|G1|SharedRestorePreservedMarksTaskExecutor::restore|||
|G1ClearBitMapTask|G1|G1ConcurrentMark::clear_bitmap|ParNew的引用处理任务||
|G1CMRemarkTask|G1|G1ConcurrentMark::finalize_marking|||
|G1ReclaimEmptyRegionsTask|G1|G1ConcurrentMark::reclaim_empty_regions|||
|G1UpdateRemSetTrackingBeforeRebuildTask|G1|G1ConcurrentMark::remark|||
|G1CMRefProcTaskProxy|G1|G1CMRefProcTaskExecutor::execute|||
|ParRestoreTask|未知|SharedRestorePreservedMarksTaskExecutor::restore|||
|G1FullGCMarkTask|G1|G1FullCollector::phase1_mark_live_objects|||
|G1FullGCPrepareTask|G1|G1FullCollector::phase2_prepare_compaction|||
|G1FullGCAdjustTask|G1|G1FullCollector::phase3_adjust_pointers|||
|G1FullGCCompactTask|G1|G1FullCollector::phase4_do_compaction|||
|G1RefProcTaskProxy|G1|G1FullGCReferenceProcessingExecutor::execute|||
|G1ParVerifyTask|G1|G1HeapVerifier::verify|||
|ParKnownGarbageTask|G1|CollectionSetChooser::rebuild|||
|G1ClearCardTableTask|G1|G1RemSetScanState::clear_card_table|||
|G1StringDedupUnlinkOrOopsDoTask|G1|G1StringDedup::unlink_or_oops_do|||

