# synchronize Lock

## Monitor Enter

### 尝试轻量锁

```c++
void ObjectSynchronizer::enter(Handle obj, BasicLock* lock, JavaThread* current) {
    markWord mark = obj->mark();
    // 是否无锁
    if (mark.is_neutral()) {
        // lock 在线程栈上分配，此步骤是记录对象的 markword 到 lock 对象中。
        lock->set_displaced_header(mark);
        // 尝试将对象从无锁变为轻量锁
        if (mark == obj()->cas_set_mark(markWord::from_pointer(lock), mark)) {
            return;
        }
    } else if (mark.has_locker() && current->is_lock_owned((address)mark.locker())) {
        // 如果已经被轻量级锁锁定，且 markword 指向的栈地址位于本线程的栈空间
        // 则相当于锁重入，此时只需要将当前栈帧的 lock 对象的 displaced_header 置为无效
        lock->set_displaced_header(markWord::from_pointer(NULL));
        return;
    }
    // 将 displaced_header 置为无效
    lock->set_displaced_header(markWord::unused_mark());
    while (true) {
        // 膨胀为重量级锁
        ObjectMonitor* monitor = inflate(current, obj(), inflate_cause_monitor_enter);
        if (monitor->enter(current)) {
            return;
        }
    }
}
```

### 锁膨胀

```c++
ObjectMonitor* ObjectSynchronizer::inflate(Thread* current, oop object, const InflateCause cause) {
    EventJavaMonitorInflate event;
    for (;;) {
        // 对象的 markword
        const markWord mark = object->mark(); 
        // 是否已经是重量锁了
        if (mark.has_monitor()) {
            ObjectMonitor* inf = mark.monitor();
            // 返回 monitor 指针
            return inf;
        }
        // markWord::INFLATING() == 0，判断是否在膨胀中
        if (mark == markWord::INFLATING()) {
            //TODO:
            read_stable_mark(object);
            continue;
        }
        // 是否是轻量锁
        if (mark.has_locker()) {
            // 创建 monitor 对象
            ObjectMonitor* m = new ObjectMonitor(object);
            // 修改被锁对象为膨胀中的状态 
            markWord cmp = object->cas_set_mark(markWord::INFLATING(), mark);
            // 判断是否cas操作成功
            if (cmp != mark) {
                // 操作失败，重试
                delete m;
                continue;       // Interference -- just retry
            }
            // 轻量锁生效时，对象 markword 中存储的是 lock record 的地址
            // lock record 对应的是持有锁线程的栈空间里的一个对象
            // 下面方法可以从 lock record 中取到锁对象原来的mark word
            markWord dmw = mark.displaced_mark_helper();
            // 在 monitor 中存储 mark word
            m->set_header(dmw);
            // 设置锁当前被哪个线程持有
            m->set_owner_from(NULL, mark.locker());
            // 由于升级为重量级锁，所以对象头存储的 mark word 需要改为 monitor 的地址
            object->release_set_mark(markWord::encode(m));
            // 添加到使用列表中
            _in_use_list.add(m);
            // 发出膨胀事件
            if (event.should_commit()) {
                post_monitor_inflate_event(&event, object, cause);
            }
            return m;
        }
        // 当前已经处于重量锁中，尝试一下能否获取到锁
        ObjectMonitor* m = new ObjectMonitor(object);
        // 在 monitor 中记录 mark word
        m->set_header(mark);
        // 尝试将对象的mark word 设置为 monitor 对象的地址
        if (object->cas_set_mark(markWord::encode(m), mark) != mark) {
            // 修改失败，删除对象
            delete m;
            m = NULL;
            continue;
        }
        // 升级为膨胀锁
        _in_use_list.add(m);
        // 发出膨胀事件
        if (event.should_commit()) {
            post_monitor_inflate_event(&event, object, cause);
        }
        return m;
    }
}
```

### monitor 进入

```c++
bool ObjectMonitor::enter(JavaThread* current) {
    // 尝试占有锁
    void* cur = try_set_owner_from(NULL, current);
    if (cur == NULL) {
        // 抢占成功
        return true;
    }
    // 判定是否锁重入
    if (cur == current) {
        // 记录重入次数
        _recursions++;
        // 锁重入
        return true;
    }
    // TODO: 不太理解，表层意思就是比较占有锁的线程是否是当前线程
    if (current->is_lock_owned((address)cur)) {
        _recursions = 1;
        set_owner_from_BasicLock(cur, current);  // Convert from BasicLock* to Thread*.
        return true;
    }
    // 设置当前线程的 _Stalled 为当前 monitor 的地址
    current->_Stalled = intptr_t(this);
    // 尝试自旋获取锁
    if (TrySpin(current) > 0) {
        current->_Stalled = 0;
        // 获取成功
        return true;
    }
    // 将 _contentions + 1
    add_to_contentions(1);
    // 如果 _contentions < 0 则需要锁收缩
    if (is_being_async_deflated()) {
        const oop l_object = object();
        if (l_object != NULL) {
            // 降级为 轻量级锁
            install_displaced_markword_in_object(l_object);
        }
        current->_Stalled = 0;
        add_to_contentions(-1);
        return false;
    }
    EventJavaMonitorEnter event;
    if (event.is_started()) {
        event.set_monitorClass(object()->klass());
        event.set_address((uintptr_t)this);
    }
    {
        JavaThreadBlockedOnMonitorEnterState jtbmes(current, this);
        // _current_pending_monitor 设置为当前 monitor 
        current->set_current_pending_monitor(this);
        // 设置当前线程为 MONITOR_WAIT 状态
        OSThreadContendState osts(current->osthread());
        for (;;) {
            ExitOnSuspend eos(this);
            {
                // 设置当前 java thread 的状态为 _thread_blocked
                ThreadBlockInVMPreprocess<ExitOnSuspend> tbivs(current, eos);
                // 尝试获取锁，如果获取不到会陷入内核态，进入等待被唤醒状态
                EnterI(current);
                current->set_current_pending_monitor(NULL);
            }
            if (!eos.exited()) {
                // 获取到锁，跳出循环
                break;
            }
        }
    }
    // 将 _contentions - 1
    add_to_contentions(-1);
    // 设置 stalled 为 0
    current->_Stalled = 0;
    if (event.should_commit()) {
        event.set_previousOwner((uintptr_t)_previous_owner_tid);
        event.commit();
    }
    // 成功获取到锁
    return true;
}
```

### 自旋等待

```c++
int ObjectMonitor::TrySpin(JavaThread* current) {
    // Knob_FixedSpin 多核 CPU 会是 0，单核是 -1
    int ctr = Knob_FixedSpin;
    if (ctr != 0) {
        // 单线程 CPU
        while (--ctr >= 0) {
            if (TryLock(current) > 0) 
                return 1;
            SpinPause();
        }
        return 0;
    }
    // 默认是 10
    for (ctr = Knob_PreSpin + 1; --ctr >= 0;) {
        if (TryLock(current) > 0) {
            // 自旋获取锁成功，_SpinDuration 默认值是 5000
            int x = _SpinDuration;
            // Knob_SpinLimit 默认值是 5000
            if (x < Knob_SpinLimit) {
                // Knob_Poverty 默认值 是 1000
                if (x < Knob_Poverty) 
                    x = Knob_Poverty;
                // Knob_BonusB 的默认值是 100
                _SpinDuration = x + Knob_BonusB;
            }
            return 1;
        }
        // 估计只是为了生成一个栈帧，这样可以让本次循环产生一个"短暂"的延迟
        SpinPause();
    }
    ctr = _SpinDuration;
    if (ctr <= 0) 
        return 0;

    if (NotRunnable(current, (JavaThread *) owner_raw())) {
        return 0;
    }
    if (_succ == NULL) {
        _succ = current;
    }
    Thread* prv = NULL;
    while (--ctr >= 0) {
        if ((ctr & 0xFF) == 0) {
            if (SafepointMechanism::should_process(current)) {
                goto Abort;           // abrupt spin egress
            }
            SpinPause();
        }
        JavaThread *ox = (JavaThread *) owner_raw();
        if (ox == NULL) {
            ox = (JavaThread *) try_set_owner_from(NULL, current);
            if (ox == NULL) {
                if (_succ == current) {
                    _succ = NULL;
                }
                int x = _SpinDuration;
                if (x < Knob_SpinLimit) {
                    if (x < Knob_Poverty) x = Knob_Poverty;
                    _SpinDuration = x + Knob_Bonus;
                }
                return 1;
            }
            prv = ox;
            goto Abort;
        }
        if (ox != prv && prv != NULL) {
            goto Abort;
        }
        prv = ox;
        if (NotRunnable(current, ox)) {
            goto Abort;
        }
        if (_succ == NULL) {
            _succ = current;
        }
    }
    {
        int x = _SpinDuration;
        if (x > 0) {
            x -= Knob_Penalty;
            if (x < 0) 
                x = 0;
            _SpinDuration = x;
        }
    }
    Abort:
    if (_succ == current) {
        _succ = NULL;
        OrderAccess::fence();
        if (TryLock(current) > 0) return 1;
    }
    return 0;
}
```

### EnterI 方法

```c++
void ObjectMonitor::EnterI(JavaThread* current) {
    if (TryLock (current) > 0) {
        return;
    }
    if (try_set_owner_from(DEFLATER_MARKER, current) == DEFLATER_MARKER) {
        add_to_contentions(1);
        return;
    }
    if (TrySpin(current) > 0) {
        return;
    }
    ObjectWaiter node(current);
    current->_ParkEvent->reset();
    node._prev   = (ObjectWaiter*) 0xBAD;
    node.TState  = ObjectWaiter::TS_CXQ;
    ObjectWaiter* nxt;
    for (;;) {
        node._next = nxt = _cxq;
        // 判定是否可以插入链表的头部
        if (Atomic::cmpxchg(&_cxq, nxt, &node) == nxt)
            // 插入成功
            break;
        if (TryLock(current) > 0) {
            return;
        }
    }
    if (nxt == NULL && _EntryList == NULL) {
        // 锁释放时，第一时间获取锁的线程
        Atomic::replace_if_null(&_Responsible, current);
    }
    int nWakeups = 0;
    int recheckInterval = 1;
    for (;;) {
        if (TryLock(current) > 0) break;
        // 如果等待相应的是自己
        if (_Responsible == current) {
            // 暂停一段时间，陷入内核态
            current->_ParkEvent->park((jlong) recheckInterval);
            recheckInterval *= 8;
            // MAX_RECHECK_INTERVAL == 1000
            if (recheckInterval > MAX_RECHECK_INTERVAL) {
                recheckInterval = MAX_RECHECK_INTERVAL;
            }
        } else {
            // 说明等待响应的线程不止一个，陷入内核态等待被唤醒
            current->_ParkEvent->park();
        }
        if (TryLock(current) > 0) break;
        if (try_set_owner_from(DEFLATER_MARKER, current) == DEFLATER_MARKER) {
            add_to_contentions(1);
            break;
        }
        OM_PERFDATA_OP(FutileWakeups, inc());
        ++nWakeups;
        if (TrySpin(current) > 0) break;
        if (_succ == current) _succ = NULL;
        OrderAccess::fence();
    }
    // 走到这里，说明获取到锁了
    // 由于获取到了锁，所以要从等待队列中移除自己
    UnlinkAfterAcquire(current, &node);
    if (_succ == current) _succ = NULL;
    if (_Responsible == current) {
        _Responsible = NULL;
        OrderAccess::fence();
    }
    // 成功获取到锁
    return;
}
```

## Monitor Exit

### 锁退出
```c++
void ObjectSynchronizer::exit(oop object, BasicLock* lock, JavaThread* current) {
    markWord mark = object->mark();
    // 锁中备份的 markword
    markWord dhw = lock->displaced_header();
    if (dhw.value() == 0) {
        return;
    }
    // 正常来说，mark 的值对应的就是 lock 的地址
    // 如果不是，说明当前的锁时重量级锁
    if (mark == markWord::from_pointer(lock)) {
        // 说明当前是轻量级锁
        // 尝试还原 对象的 mark word 为原值
        if (object->cas_set_mark(dhw, mark) == mark) {
            // 说明当前还是轻量级锁，且解锁成功
            return;
        }
    }
    // 走到这里，说明当前是重量级锁
    // 获取锁膨胀后的 monitor 对象
    ObjectMonitor* monitor = inflate(current, object, inflate_cause_vm_internal);
    monitor->exit(current);
}
```

### 监视器退出

```c++
void ObjectMonitor::exit(JavaThread* current, bool not_suspended) {
    void *cur = owner_raw();
    // 判定监视器中的 owner 是不是自己
    if (current != cur) {
        // 不是自己
        if (current->is_lock_owned((address) cur)) {
            set_owner_from_BasicLock(cur, current);  // Convert from BasicLock* to Thread*.
            _recursions = 0;
        } else {
            return;
        }
    }
    // 判定是否存在锁重入
    if (_recursions != 0) {
        // 锁重入了，由于都是同一个线程，所以无需 cas
        _recursions--;        // this is simple recursive enter
        return;
    }
    _Responsible = NULL;
    for (;;) {
        // 清理 owner 也就是释放锁
        release_clear_owner(current);
        // 强制刷回主存
        OrderAccess::storeload();
        if ((intptr_t(_EntryList) | intptr_t(_cxq)) == 0 || _succ != NULL) {
            // 等待队列为空
            return;
        }
        // 这一步就是判定一下，锁是不是已经被抢走了
        if (try_set_owner_from(NULL, current) != NULL) {
            // 锁被抢走了
            return;
        }
        ObjectWaiter *w = NULL;
        w = _EntryList;
        if (w != NULL) {
            ExitEpilog(current, w);
            return;
        }
        // 最后一个进入等待队列的线程
        w = _cxq;
        if (w == NULL) continue;
        for (;;) {
            // 尝试将 _cxq 置为 null
            ObjectWaiter *u = Atomic::cmpxchg(&_cxq, w, (ObjectWaiter *) NULL);
            if (u == w) 
                // 操作成功
                break;
            w = u;
        }
        // 等待列表的第一个元素
        _EntryList = w;
        ObjectWaiter *q = NULL;
        ObjectWaiter *p;
        for (p = w; p != NULL; p = p->_next) {
            p->TState = ObjectWaiter::TS_ENTER;
            p->_prev = q;
            q = p;
        }
        if (_succ != NULL) continue;
        w = _EntryList;
        if (w != NULL) {
            ExitEpilog(current, w);
            return;
        }
    }
}
```