# jvm 查找死锁

## 结构体

```c++
class VM_FindDeadlocks: public VM_Operation {
    bool              _concurrent_locks;
    DeadlockCycle*    _deadlocks;
    outputStream*     _out;
    ThreadsListSetter _setter;
};
```

```c++
class DeadlockCycle : public CHeapObj<mtInternal> {
    bool _is_deadlock;
    GrowableArray<JavaThread*>* _threads;
    DeadlockCycle*              _next;
};
```

## 显示死锁

```c++
void VM_FindDeadlocks::doit() {
    _setter.set();
    _deadlocks = ThreadService::find_deadlocks_at_safepoint(_setter.list(), _concurrent_locks);
    if (_out != NULL) {
        int num_deadlocks = 0;
        for (DeadlockCycle* cycle = _deadlocks; cycle != NULL; cycle = cycle->next()) {
            num_deadlocks++;
            cycle->print_on_with(_setter.list(), _out);
        }
        if (num_deadlocks == 1) {
            _out->print_cr("\nFound 1 deadlock.\n");
            _out->flush();
        } else if (num_deadlocks > 1) {
            _out->print_cr("\nFound %d deadlocks.\n", num_deadlocks);
            _out->flush();
        }
    }
}
```

```c++
void DeadlockCycle::print_on_with(ThreadsList * t_list, outputStream* st) const {
    st->cr();
    st->print_cr("Found one Java-level deadlock:");
    st->print("=============================");
    
    JavaThread* currentThread;
    ObjectMonitor* waitingToLockMonitor;
    oop waitingToLockBlocker;
    int len = _threads->length();
    for (int i = 0; i < len; i++) {
        currentThread = _threads->at(i);
        // 使用 synchronized 会产生 monitor
        waitingToLockMonitor = (ObjectMonitor*)currentThread->current_pending_monitor();
        // 使用 LockSupport.park() 方法，会把 lock 对象设为 park_blocker
        waitingToLockBlocker = currentThread->current_park_blocker();
        st->cr();
        // 打印线程名称
        st->print_cr("\"%s\":", currentThread->get_thread_name());
        const char* owner_desc = ",\n  which is held by";
        if (waitingToLockMonitor != NULL) {
            // XX 线程在等待对 monitor XXX 加锁
            st->print("  waiting to lock monitor " INTPTR_FORMAT, p2i(waitingToLockMonitor));
            // 监视器关联对象
            oop obj = (oop)waitingToLockMonitor->object();
            if (obj != NULL) {
                // 打印对象的地址和类名
                st->print(" (object " INTPTR_FORMAT ", a %s)", p2i(obj),
                   obj->klass()->external_name());
                if (!currentThread->current_pending_monitor_is_from_java()) {
                    // 当前锁不在 java 的栈帧中，所以是在 jni 调用时产生了锁等待
                    owner_desc = "\n  in JNI, which is held by";
                }
            } else {
                // monitor 一定要关联一个对象，但发现没有，则这是一个 jvm 层面的锁
                owner_desc = " (JVMTI raw monitor),\n  which is held by";
            }
            // 查一下持有锁的线程是哪个，
            currentThread = Threads::owning_thread_from_monitor_owner(t_list,
                                                                (address)waitingToLockMonitor->owner());
        }
        
    }
    
}
```