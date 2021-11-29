# CMS Thread
## 创建过程
线程的声明位于CMSCollector
```c++
CMSCollector::CMSCollector(ConcurrentMarkSweepGeneration* cmsGen,
                CardTableRS*                   ct,
                ConcurrentMarkSweepPolicy*     cp){
    _conc_workers = new YieldingFlexibleWorkGang("CMS Thread", ConcGCThreads, true);  
    _conc_workers->initialize_workers();
}
```

由于也属于AbstractWorkGang的子类，所以创建过程与 GC Thread 类似
## run方法
线程启动后要执行的第一个方法就是run方法，YieldingFlexibleGangWorker的run方法内容如下：

```c++
void AbstractGangWorker::run() {
    initialize();
    loop();
}
void YieldingFlexibleGangWorker::loop() {
    while (true) {
        yf_gang()->internal_worker_poll(&data);
        // 后面的逻辑主要是在处理 data.task() 这个任务
    }
}
```

data对象是个队列，添加元素的方法位于下面
```c++
void YieldingFlexibleWorkGang::start_task(YieldingFlexibleGangTask* new_task) {
    _task = new_task;
    monitor()->notify_all();
}
```

## 任务列表
### CMSConcMarkingTask
位置：CMSCollector::do_marking_mt
```c++
// concurrentMarkSweepGeneration.cpp
bool CMSCollector::do_marking_mt() {
    CMSConcMarkingTask tsk(this, cms_space, conc_workers(), task_queues());
    conc_workers()->start_task(&tsk);
    while (tsk.yielded()) {
        tsk.coordinator_yield();
        conc_workers()->continue_task(&tsk);
    }
}

bool CMSCollector::markFromRootsWork() {
    bool result = false;
    if (CMSConcurrentMTEnabled && ConcGCThreads > 0) {
        result = do_marking_mt();
    }
    return result;
}

bool CMSCollector::markFromRoots() {
    bool res = markFromRootsWork();
    return res;
}

void CMSCollector::collect_in_background(GCCause::Cause cause) {
    switch (_collectorState) {
    case Marking:
        markFromRoots();
        break;
    }
}
```

#### 调用顺序

因为collect_in_background 是在CMS Main Thread中循环执行，所以顺序为 CMS Main Thread -> CMS Thread

#### 中断原因

该线程池的特性是task可以被中断，且中断后还能继续执行。主要工作是在并发标记阶段执行标记工作。但是什么原因会导致中断呢？下面探究一下。
[中断原因](cms-CMS_Thread-yield)

#### 中断检查点

中断的必要条件满足之后并不会立即中断，而是通过在线程执行过程中设置一些检查点，在检查点处处理中断的情况。 