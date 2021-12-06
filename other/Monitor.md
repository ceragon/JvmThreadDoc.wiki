# Monitor

## 概述

监视器的主要方法有以下三个方法

```c++
class Monitor : public CHeapObj<mtSynchronizer> {
    void Monitor::lock() {
    }
    void Monitor::lock() {
    }
    bool Monitor::wait(bool no_safepoint_check, long timeout,
                   bool as_suspend_equivalent) {
    }
    bool Monitor::notify() {
    }
}
```

## lock 方法

1. 方法的调用栈如下

```c++
void Monitor::lock() {
  this->lock(Thread::current());
}
void Monitor::lock(Thread * Self) {
    // 省略其他代码
    ILock(Self);
    set_owner(Self);
}
```
2. 省略掉不关键的代码，只看 ILock 方法
```c++
void Monitor::ILock(Thread * Self) {
    if (TryFast()) {
        return;
    }
    // 后面的代码是监视器相关，如果获取锁失败就进入等待队列，或者主动调用park()，然后等待被调用unpark()
}
```
3. 先看下 TryFast() 的方法内容。大致就是先用cas的方式加锁，并返回结果

```c++
int Monitor::TryFast() {
    // 尝试将 _LockWord.FullWord 的值设置为 _LBIT，也就是 1 
    intptr_t v = Atomic::cmpxchg(_LBIT, &_LockWord.FullWord, (intptr_t)0);  // agro ...
    // 如果目标的值是0，就设置为_LBIT, 并返回0.
    // 如果目标的值非0，则什么也不做，并返回目标值
    // 表示设置成功
    if (v == 0) return 1;
    for (;;) {
        // 如果已经被其他线程设置了，就返回 0
        if ((v & _LBIT) != 0) return 0;
        // 再次尝试将_LockWord.FullWord 的第一位设置为1
        const intptr_t u = Atomic::cmpxchg(v|_LBIT, &_LockWord.FullWord, v);
        // 如果返回值和期望值一样，则设置成功
        if (v == u) return 1;
        v = u;
    }
}
```
4. 所以 lock() 方法的作用就是获取锁，获取不到就等待

## unlock 方法
1. 方法的调用栈如下 
```c++
void Monitor::unlock() {
    set_owner(NULL);
    IUnlock(false);
}
```
2. 看下 IUnlock 解锁方法的具体内容
```c++
void Monitor::IUnlock(bool RelaxAssert) {
    // 主要作用是将 lock 方法中标记的 _LBIT 位还原成0
     OrderAccess::release_store(&_LockWord.Bytes[_LSBINDEX], jbyte(0)); // drop outer lock
     // 省略后面的代码，如果unlock之前调用过lock，则解锁一定成功，并唤醒其他等待锁的线程
}
```

## wait 方法
1. 方法的调用栈如下
```c++
bool Monitor::wait(bool no_safepoint_check, long timeout, bool as_suspend_equivalent) {
    set_owner(NULL);
    wait_status = IWait(Self, timeout);
}
```
2. IWait 方法的具体内容如下：
```c++
int Monitor::IWait(Thread * Self, jlong timo) {
    // 1. Enqueue Self on WaitSet - currently prepend
    Thread::muxAcquire(_WaitLock, "wait:WaitLock:Add");
    ESelf->ListNext = _WaitSet;
    _WaitSet = ESelf;
    Thread::muxRelease(_WaitLock);
    // 2. unlock - drop the outer lock
    IUnlock(true);
    // 3. wait for either notification or timeout
    for (;;) {
        if (ESelf->Notified) break;
        int err = ParkCommon(ESelf, timo);
        if (err == OS_TIMEOUT) break;
    }
    // 4. lock - reentry - reacquire the outer lock
    ILock(Self);
    // 省略diamante
    
}
```
3. 可以看到 IWait 方法的第2个步骤会把 lock() 获取到的锁进行释放。之后会进入循环等待 Notified 被设置位ture的状态

## notify 方法
1. 方法的调用栈如下：
```c++
bool Monitor::notify() {
    Thread::muxAcquire(_WaitLock, "notify:WaitLock");
    // 先获取锁，再将 Notified 置为 true
    nfy->Notified = 1;
    // 然后会调用 unPark() 方法唤醒park中的线程
}
```

