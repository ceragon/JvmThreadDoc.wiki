# 介绍

看openjdk11的源码，随笔记录一些东西。主要是从JVM线程模型的视角并结合源码来深入了解每个线程的主要工作内容，施工中。。。。。。

# 各种 GC 的线程模型

## CMS GC 的线程模型

| 线程名称                    | 数量 | 源码位置                                  | 深入解读                                         |
|-------------------------|----|---------------------------------------|----------------------------------------------|
| Java                    | N  | 无                                     | 无                                            |
| GC Thread               | N  | cmsHeap.cpp:76                        | [GC Thread](cms-GC_Thread)                   |
| CMS Thread              | N  | concurrentMarkSweepGeneration.cpp:537 | [CMS Thread](cms-CMS_Thread)                 |
| CMS Main Thread         | 1  | concurrentMarkSweepThread.cpp:106     | [CMS Main Thread](cms-CMS_Main_Thread)       |
| VMThread                | 1  | thread.cpp:3820                       | [VM Thread](cms-VM_Thread)                   |
| Reference Handler       | 1  | Reference.java:297                    |                                              |
| Finalizer               | 1  | Finalizer.java:149                    |                                              |
| Signal Dispatch         | 1  | os.cpp:450                            |                                              |
| Service Thread          | 1  | serviceThread.cpp:48                  |                                              |
| C1 CompilerThread       | 1  | compileBroker.cpp:904                 |                                              |
| C2 CompilerThread       | 1  | compileBroker.cpp:884                 | [C2 CompilerThread](share-C2_CompilerThread) |
| Sweeper thread          | 1  | compileBroker.cpp:921                 |                                              |
| Common-Cleaner          | 1  | CleanerFactory.java:48                |                                              |
| VM Periodic Task Thread | 1  | thread.cpp:1515                       |                                              |

## G1 GC 的线程模型

| 线程名称                     | 数量 | 源码位置                               | 深入解读                                                    |
|--------------------------|----|------------------------------------|---------------------------------------------------------|
| Java                     | N  | 无                                  | 无                                                       |
| GC Thread                | N  | g1CollectedHeap.cpp:1459           | [GC Thread](g1-GC_Thread)                               |
| G1 Main Marker           | 1  | g1ConcurrentMarkThread.cpp:87      | [G1 Main Marker](g1-G1_Main_Marker)                     |
| G1 Conc                  | N  | g1ConcurrentMark.cpp:436           | [G1 Conc](g1-G1_Conc)                                   |
| G1 Refine                | N  | g1ConcurrentRefineThread.cpp:55    | [G1 Refine](g1-G1_Refine)                               |
| G1 Young RemSet Sampling | 1  | g1YoungRemSetSamplingThread.cpp:41 | [G1 Young RemSet Sampling](g1-G1_Young_RemSet_Sampling) |
| VMThread                 | 1  | thread.cpp:3820                    | [VM Thread](g1-VM_Thread)                               |
| Reference Handler        | 1  | Reference.java:297                 |                                                         |
| Finalizer                | 1  | Finalizer.java:149                 |                                                         |
| Signal Dispatch          | 1  | os.cpp:450                         |                                                         |
| Service Thread           | 1  | serviceThread.cpp:48               |                                                         |
| C1 CompilerThread        | 1  | compileBroker.cpp:904              |                                                         |
| C2 CompilerThread        | 1  | compileBroker.cpp:884              | [C2 CompilerThread](share-C2_CompilerThread)            |
| Sweeper thread           | 1  | compileBroker.cpp:921              |                                                         |
| Common-Cleaner           | 1  | CleanerFactory.java:48             |                                                         |
| VM Periodic Task Thread  | 1  | thread.cpp:1515                    |                                                         |

## Z GC 的线程模型

> 未完成

| 线程名称                    | 数量 | 源码位置                   | 深入解读                                                    |
|-------------------------|----|------------------------|---------------------------------------------------------|
| Java                    | N  | 无                      | 无                                                       |
| ZWorker                 | N  | zWokers.cpp:65         | [GC Thread](g1-GC_Thread)                               |
| ZUnmapper               | 1  | zUnmapper.cpp:39       | [G1 Main Marker](g1-G1_Main_Marker)                     |
| ZUncommitter            | 1  | zUncommitter.cpp:39    | [G1 Conc](g1-G1_Conc)                                   |
| ZDriver                 | 1  | zDriver.cpp:214        | [G1 Refine](g1-G1_Refine)                               |
| ZDirector               | 1  | zDirector.cpp:39       | [G1 Young RemSet Sampling](g1-G1_Young_RemSet_Sampling) |
| ZStat                   | 1  | zStat.cpp:869          | [G1 Young RemSet Sampling](g1-G1_Young_RemSet_Sampling) |
| RuntimeWorker           | N  | zRuntimeWorkers.cpp:61 | [G1 Young RemSet Sampling](g1-G1_Young_RemSet_Sampling) |
| VMThread                | 1  | thread.cpp:3820        | [VM Thread](g1-VM_Thread)                               |
| Reference Handler       | 1  | Reference.java:297     |                                                         |
| Finalizer               | 1  | Finalizer.java:149     |                                                         |
| Signal Dispatch         | 1  | os.cpp:450             |                                                         |
| Service Thread          | 1  | serviceThread.cpp:48   |                                                         |
| C1 CompilerThread       | 1  | compileBroker.cpp:904  |                                                         |
| C2 CompilerThread       | 1  | compileBroker.cpp:884  | [C2 CompilerThread](share-C2_CompilerThread)            |
| Sweeper thread          | 1  | compileBroker.cpp:921  |                                                         |
| Common-Cleaner          | 1  | CleanerFactory.java:48 |                                                         |
| VM Periodic Task Thread | 1  | thread.cpp:1515        |                                                         |

# G1 GC 相关

- [G1 垃圾收集器简介](第1部分：G1垃圾收集器简介)
- [G1 Young GC 启动条件解析](g1-evacuation_Young_GC_Condition)
- [G1 GC 启动并发标记的解析](g1-mark-Conc_Mark)
- [G1 Mixed GC 启动条件解析](g1-evacuation-Mixed_GC_Condition)