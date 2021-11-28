# 介绍
看openjdk11的源码，随笔记录一些东西。施工中。。。。。。
# CMS GC 的线程模型

|线程名称|数量|源码位置|深入解读|
|---|---|---|---|
|Java|N|无|无|
|GC Thread|N|cmsHeap.cpp:76|[GC Thread](cms-thread-GC_Thread)|
|CMS Thread|N|concurrentMarkSweepGeneration.cpp:537|[CMS Thread](cms-thread-CMS_Thread)|
|CMS Main Thread|1|concurrentMarkSweepThread.cpp:106|[CMS Main Thread](cms-thread-CMS_Main_Thread)|
|VMThread|1|thread.cpp:3820|[VM Thread](cms-thread-VM_Thread)|
|Reference Handler|1|Reference.java:297||
|Finalizer|1|Finalizer.java:149||
|Signal Dispatch|1|os.cpp:450||
|Service Thread|1|serviceThread.cpp:48||
|C1 CompilerThread|1|compileBroker.cpp:904||
|C2 CompilerThread|1|compileBroker.cpp:884||
|Sweeper thread|1|compileBroker.cpp:921||
|Common-Cleaner|1|CleanerFactory.java:48||
|VM Periodic Task Thread|1|thread.cpp:1515||