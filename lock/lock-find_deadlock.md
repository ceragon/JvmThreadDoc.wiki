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
        
    }
    
}
```