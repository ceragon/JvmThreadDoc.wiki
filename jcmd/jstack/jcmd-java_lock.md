# java lock

## 打印锁信息

```c++
void javaVFrame::print_lock_info_on(outputStream* st, int frame_count) {
    if (frame_count == 0) {
        // 栈顶
        // 如果栈顶的方法名称是 wait，且方法所属的类是 Object 
        if (method()->name() == vmSymbols::wait_name() &&
                method()->method_holder()->name() == vmSymbols::java_lang_Object()) {
            const char *wait_state = "waiting on";
            // 局部变量表
            StackValueCollection* locs = locals();
            if (!locs->is_empty()) {
                // 局部变量表不会空
                // 由于当前的方法名叫 wait，且就在 Object 类中
                // 那么 this 就是锁对象，而 this 在局部变量表的第 0 位
                StackValue* sv = locs->at(0);
                if (sv->type() == T_OBJECT) {
                    // 再次确认类型是 Object
                    Handle o = locs->at(0)->get_obj();
                    // 打印方法名称和 waiting on
                    print_locked_object_class_name(st, o, wait_state);
                }
            } else {
                st->print_cr("\t- %s <no object reference available>", wait_state);
            }
        } else if (thread()->current_park_blocker() != NULL) {
            oop obj = thread()->current_park_blocker();
            Klass* k = obj->klass();
            // park 状态，等待被 k 唤醒 ?
            st->print_cr("\t- %s <" INTPTR_FORMAT "> (a %s)", "parking to wait for ", p2i(obj), k->external_name());
        }
    }
    // 本帧中，所有的 monitor 
    GrowableArray<MonitorInfo*>* mons = monitors();
    if (!mons->is_empty()) {
        bool found_first_monitor = false;
        for (int index = (mons->length()-1); index >= 0; index--) {
            MonitorInfo* monitor = mons->at(index);
            if (monitor->eliminated() && is_compiled_frame()) {
                // 被淘汰，或者是编译后的帧
                if (monitor->owner_is_scalar_replaced()) {
                    Klass* k = java_lang_Class::as_Klass(monitor->owner_klass());
                    st->print("\t- eliminated <owner is scalar replaced> (a %s)", k->external_name());
                } else {
                    Handle obj(THREAD, monitor->owner());
                    if (obj() != NULL) {
                        print_locked_object_class_name(st, obj, "eliminated");
                    }
                }
                continue;
            }
            // 此 owner 非彼 owner，是 monitor 关联的锁对象
            if (monitor->owner() != NULL) {
                markOop mark = NULL;
                const char *lock_state = "locked";
                if (!found_first_monitor && frame_count == 0) {
                    // 栈顶，而且是第一个 monitor
                    // 取出锁对象的 mark
                    mark = monitor->owner()->mark();
                    // 1. 锁对象当前也得处于重量锁状态
                    // 2. 满足以下条件之一：
                    //      2-1. mark 中标记的 monitor 与 线程正在等待获取锁的 monitor 一致
                    //      2-2. 没有持有这个锁
                    if (mark->has_monitor() &&
                          ( // we have marked ourself as pending on this monitor
                            mark->monitor() == thread()->current_pending_monitor() ||
                            // we are not the owner of this monitor
                            !mark->monitor()->is_entered(thread())
                          )) {
                        lock_state = "waiting to lock";
                    } else {
                        mark = NULL;
                    }
                } else if (frame_count != 0) {
                    // 锁对象的 mark
                    mark = monitor->owner()->mark();
                    // 1. 锁对象当前也得处于重量锁状态
                    // 2. 满足以下条件之一：
                    //      2-1. mark 中标记的 monitor 与 线程正在等待获取锁的 monitor 一致
                    //      2-2. 没有持有这个锁
                    if (mark->has_monitor() &&
                          ( // we have marked ourself as pending on this monitor
                            mark->monitor() == thread()->current_pending_monitor() ||
                            // we are not the owner of this monitor
                            !mark->monitor()->is_entered(thread())
                          )) {
                        lock_state = "waiting to re-lock in wait()";
                    } else {
                        mark = null;
                    }
                } 
                print_locked_object_class_name(st, Handle(THREAD, monitor->owner()), lock_state);
                found_first_monitor = true;
            }
        }
    }
}

```

print_locked_object_class_name

```c++
void javaVFrame::print_locked_object_class_name(outputStream* st, Handle obj, const char* lock_state) {
    if (obj.not_null()) {
        st->print("\t- %s <" INTPTR_FORMAT "> ", lock_state, p2i(obj()));
        if (obj->klass() == SystemDictionary::Class_klass()) {
            st->print_cr("(a java.lang.Class for %s)", java_lang_Class::as_external_name(obj()));
        } else {
            Klass* k = obj->klass();
            st->print_cr("(a %s)", k->external_name());
        }
    }
}
```