# monitor

## 结构体

```c++
class Monitor : public CHeapObj<mtSynchronizer> {
    SplitWord _LockWord ;
    Thread * volatile _owner;
    ParkEvent * volatile _EntryList ;
    ParkEvent * volatile _OnDeck ;
    volatile intptr_t _WaitLock [1] ;
    ParkEvent * volatile  _WaitSet ;
    volatile bool     _snuck;
    char _name[MONITOR_NAME_LEN];
};
```

### 关于 SplitWord

- SplitWord 构造允许我们将争用队列 (cxq) 与锁定字节放在一起。
- 队列元素是 ParkEvents，它们始终在 256 字节地址上对齐 - ParkEvent 的最低有效字节始终为 0。
- 将锁定字节与队列并置使我们能够轻松避免 lock() 中的竞争
- 如果我们要为争用队列和锁定指示器使用两个完全独立的字段。
- 具体来说，托管使我们免受竞争，即线程可能在锁持有者将外部锁放入 unlock() 快速路径后立即将自己排入 lock() 慢速路径。
- Colocation 允许我们使用快速路径 unlock() 形式，该形式使用 A MEMBAR 而不是 CAS。
- 在许多平台上，MEMBAR 的本地延迟低于 CAS。
- 请参阅：+ http://blogs.sun.com/dave/entry/biased_locking_in_hotspot + http://blogs.sun.com/dave/resource/synchronization-public2.pdf 
- 请注意，我们**不**使用单词撕裂经典的感觉。 
- lock() 快速路径将 CAS 锁定字，而 unlock() 快速路径将存储到位于锁定字内的锁定字节中。
- 我们依赖于我们所有的参考平台都具有连贯和原子字节访问的事实。
- 更准确地说，字节存储以安全、健全和预期的方式对包含字节的全字的 CAS、ST 和 LD 进行互操作。
- 如果您将 HotSpot 移植到不是这种情况的平台，那么您需要从以下位置更改 unlock() 快速路径：
- STB;MEMBAR #storeload; 
- LDN 到密码的全字 CAS。

## lock&unlock

### lock

```c++
void Monitor::lock() {
    this->lock(Thread::current());
}
```

```c++
void Monitor::lock(Thread * Self) {
    if (TryFast()) {
        // 说明加锁成功
 Exeunt:
        // _owner 修改为 Self
        set_owner(Self);
        return;
    }
    // 如果当前是 VM Thread，并且处在安全点开启状态，则直接抢占锁。
    bool can_sneak = Self->is_VM_thread() && SafepointSynchronize::is_at_safepoint();
    // 只要锁没有人在使用，就直接抢占
    if (can_sneak && _owner == NULL) {
        _snuck = true;
        // 由 VM_Thread 抢占锁
        goto Exeunt;
    }
    // 尝试自旋获取锁
    if (TrySpin(Self)) goto Exeunt;
    // 检查线程能否阻塞，如果是 VM Thread 则不允许阻塞
    check_block_state(Self);
    if (Self->is_Java_thread()) {
        // 当前是 java 线程
        // tbivm 用于记录当前线程的 PC 计数器的值
        ThreadBlockInVM tbivm((JavaThread *) Self);
        ILock(Self);
    } else {
        ILock(Self);
    }
    goto Exeunt;
}
```

#### TryFast

尝试将最低有效位变为 1

```c++
const intptr_t _LBIT = 1;
int Monitor::TryFast() {
    // 如果 &_LockWord.FullWord 指向的内容是0，则更改为1。
    // 返回 _LockWord.FullWord 的旧值
    intptr_t v = Atomic::cmpxchg(_LBIT, &_LockWord.FullWord, (intptr_t)0);  // agro ...
    // 旧值为0，说明加锁成功
    if (v == 0) return 1;

    for (;;) {
        // 如果 v的最低位是1，则说明已经被其他线程加锁了
        if ((v & _LBIT) != 0) return 0;
        // 说明最低位是 0。再次尝试让最低位变为 1
        const intptr_t u = Atomic::cmpxchg(v|_LBIT, &_LockWord.FullWord, v);
        // u 是旧值，如果旧值和期望值相等，说明加锁成功
        if (v == u) return 1;
        // 重试
        v = u;
    }
}
```

#### TrySpin

```c++
int Monitor::TrySpin(Thread *const Self) {
    // 如果可以加锁成功，就返回成功
    if (TryLock()) return 1;
    // 只要不是多核系统，就返回失败（单核没必要自旋）
    if (!os::is_MP()) return 0;

    int Probes = 0;
    int Delay = 0;
    // 自旋尝试次数
    int SpinMax = 20;
    for (;;) {
        intptr_t v = _LockWord.FullWord;
        if ((v & _LBIT) == 0) {
            // 当前没有加锁，尝试 cas 获取锁。方法是将最低有效位置为1
            if (Atomic::cmpxchg(v | _LBIT, &_LockWord.FullWord, v) == v) {
                // 只要旧值 == 期望值，就说嘛加锁成功
                return 1;
            }
            continue;
        }
        // cpu 休息一下
        SpinPause();
        // 自旋次数 +1
        ++Probes;
        // 是否超过自旋次数
        if (Probes > SpinMax) return 0;
        // 0x7 == 111。就是对8取余
        if ((Probes & 0x7) == 0) {
            // 0x7FF = 111_1111_1111
            // 第一次：1
            // 第二次: 11
            // 第三次: 111
            Delay = ((Delay << 1) | 1) & 0x7FF;
            // CONSIDER: Delay += 1 + (Delay/4); Delay &= 0x7FF ;
        }
        // 如果 OFFPROC 中止旋转，请考虑检查 _owner 的 schedctl 状态。 
        // 如果所有者是OFFPROC，那么锁定将不会及时被释放，这表明旋转不会富有成效或盈利。
        // 暂停“延迟”时间单位 - 当前实现中的迭代。 
        // 避免在停滞时产生一致性流量。
        // 可能的延迟方式：PAUSE、SLEEP、MEMBAR #sync、MEMBAR #halt、wr %g0、%asi、gethrtime、rdstick、rdtick、rdtsc 等。
        // 请注意，在 Niagara 级系统上，我们希望在 自旋循环。 
        // N1 和弟兄们在 xbar 上将 L1$ 写入 L2$。 
        // 此外，它们没有像传统 SPARC 处理器那样的 W$。 
        // 我们目前使用 Marsaglia Shift-Xor RNG 循环。
        
        // 看不懂，总之就是延迟一定的时间再循环
        if (Self != NULL) {
            jint rv = Self->rng[0];
            for (int k = Delay; --k >= 0;) {
                rv = MarsagliaXORV(rv);
                if (SafepointMechanism::poll(Self)) return 0;
            }
            Self->rng[0] = rv;
        } else {
            Stall(Delay);
        }
    }
}
```

#### TryLock

```c++
int Monitor::TryLock() {
    intptr_t v = _LockWord.FullWord;
    for (;;) {
        // 说明已经被加锁了 
        if ((v & _LBIT) != 0) return 0;
        // 尝试将最低位置为1
        const intptr_t u = Atomic::cmpxchg(v | _LBIT, &_LockWord.FullWord, v);
        // 返回的 _LockWord.FullWord 旧值与预期值相等，说明加锁成功
        if (v == u) return 1;
        // 重试
        v = u;
    }
}
```

#### ILock

```c++
void Monitor::ILock(Thread * Self) {
    // 调用快速获取锁的方法，尝试将锁的最低位置为 1
    if (TryFast()) {
        // 成功
 Exeunt:        
        return;
    }
    // 线程的 _MutexEvent
    ParkEvent * const ESelf = Self->_MutexEvent;
    // 再次自旋获取锁，尽量避免进入等待
    if (TrySpin(Self)) goto Exeunt;
    // 重置 event
    ESelf->reset();
    // 指令和编译器双重屏障
    OrderAccess::fence();
    // 最后一次尝试加锁。如果加锁成功，则返回 1.否则将自己记录为最后一个尝试获得锁的线程
    if (AcquireOrPush(ESelf)) goto Exeunt;
    // 加入编译器屏障，从内存中加载 _OnDeck 的值，只要值不是自己就循环
    while (OrderAccess::load_acquire(&_OnDeck) != ESelf) {
        ParkCommon(ESelf, 0);
    }
    for (;;) {
        if (TrySpin(Self)) break;
        ParkCommon(ESelf, 0);
    }
    _OnDeck = NULL;
    goto Exeunt;
}
```

#### AcquireOrPush

```c++
inline int Monitor::AcquireOrPush(ParkEvent *ESelf) {
    intptr_t v = _LockWord.FullWord;
    for (;;) {
        if ((v & _LBIT) == 0) {
            // 无锁，所以又一次尝试加锁
            const intptr_t u = Atomic::cmpxchg(v | _LBIT, &_LockWord.FullWord, v);
            if (u == v) return 1;        // indicate acquired
            v = u;
        } else {
            // 有锁
            // 此时锁信息存储的就是 ParkEvent 的指针，在当前线程的 ParkEvent 中记录这个指针信息
            ESelf->ListNext = (ParkEvent *) (v & ~_LBIT);
            // 尝试把信息替换成自己的信息，因为自己是最后一个进来的
            const intptr_t u = Atomic::cmpxchg(intptr_t(ESelf) | _LBIT, &_LockWord.FullWord, v);
            // 替换成功就返回 0
            if (u == v) return 0;        // indicate pushed onto cxq
            // 替换失败了？重试一次
            v = u;
        }
    }
}
```

#### ParkCommon

```c++
static int ParkCommon(ParkEvent *ev, jlong timo) {
    int err = OS_OK;
    if (0 == timo) {
        ev->park();
    } else {
        err = ev->park(timo);
    }
    return err;
}
```

```c++
void os::PlatformEvent::park() {
    int v;
    for (;;) {
        // 当前线程的 ParkEvent 的 _event 变量
        v = _event;
        // cas 将 _event - 1
        if (Atomic::cmpxchg(v - 1, &_event, v) == v) break;
    }
    if (v == 0) { // Do this the hard way by blocking ...
        // 旧值为0 才会进入
        // 锁住线程唯一的 mutex
        int status = pthread_mutex_lock(_mutex);
        
        ++_nParked;
        while (_event < 0) {
            // OS-level "spurious wakeups" are ignored
            status = pthread_cond_wait(_cond, _mutex);
        }
        --_nParked;

        _event = 0;
        // 解锁
        status = pthread_mutex_unlock(_mutex);
        OrderAccess::fence();
    }
}
```

## 通用方法

### pthread_mutex_lock

```c
int
PTHREAD_MUTEX_LOCK (pthread_mutex_t *mutex)
{
    
}
```