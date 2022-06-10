# 解释执行的 monitor

## 结构体

```c++
class BasicObjectLock {
    BasicLock _lock;
    // 锁对象的地址
    oop       _obj;
    static int obj_offset_in_bytes()                    {
        return offset_of(BasicObjectLock, _obj);  
    }
};
```

```c++
class BasicLock {
    volatile markOop _displaced_header;
    void         set_displaced_header(markOop header)   { _displaced_header = header; }
};
```

## 字节码

### monitorEnter

初始情况

| 索引  | 名称                   | 介绍  |
|-----|----------------------|-----|
| 0   | save rbp             |     |
| -9  | initial_sp           |     |
| -9  | monitor_block_top    |     |

有一个值之后

| 索引  | 名称                   | 介绍  |
|-----|----------------------|-----|
| 0   | save rbp             |     |
| -9  | initial_sp           |     |
| -10 | monitor_block_top    |     |

有两个不同值之后

| 索引  | 名称                   | 介绍  |
|-----|----------------------|-----|
| 0   | save rbp             |     |
| -9  | initial_sp           |     |
| -11 | monitor_block_top    |     |

```c++
REGISTER_DECLARATION(Register, c_rarg1, rsi);
void TemplateTable::monitorenter() {
    // 调用 monitorEnter 之前需要保证 synchronize 的对象在操作数栈的栈顶，也就是 rax 寄存器
    // 监视的对象不能为空，否则会空指针异常
    __ null_check(rax);
    // rsi 寄存器   
    Register rmon = c_rarg1;
    // 异或  相同为0，则 rmon 最终为0     
    __ xorl(rmon, rmon); // points to free slot or NULL
    {
        // 初始情况下，rtop，rbot 是一个值
        Label entry, loop, exit;
        // rbp 栈帧基址，monitor_block_top 存储在了栈上的偏移 9 的位置
        const Address monitor_block_top(rbp, 
                                        frame::interpreter_frame_monitor_block_top_offset * wordSize);
        // rcx
        Register rtop = c_rarg3;
        
        // 将 monitor_block_top 置入 rcx 中
        __ movptr(rtop, monitor_block_top);
        // 这里存储的是栈帧顶部的地址
        const Address monitor_block_bot(rbp, 
                                        frame::interpreter_frame_initial_sp_offset * wordSize);
        // rdx
        Register rbot = c_rarg2;
        // rbot: monitor_block 的底部
        __ lea(rbot, monitor_block_bot);
        // 跳转到 entry 标签
        __ jmpb(entry);
        
        // loop 开始 ======================
        // loop 标签处
        __ bind(loop);
        // monitor_block_top 存储的是 BasicObjectLock 结构体
        // 查看一下结构体中锁对象的位置是否没被占用
        __ cmpptr(Address(rtop, BasicObjectLock::obj_offset_in_bytes()), (int32_t) NULL_WORD);
        // 比较并移动，如果锁对象的位置没有被占用
        // 将 monitor_block_top 值放入 rmon: rsi 寄存器
        __ cmovptr(Assembler::equal, rmon, rtop);
        // 比较一下 rax 中存储的锁对象地址，和 monitor_block_top 或者说栈上存储的地址是否一样
        __ cmpptr(rax, Address(rtop, BasicObjectLock::obj_offset_in_bytes()));
        // 一样的话跳转到 exit 标签
        __ jccb(Assembler::equal, exit);
        const int entry_size = frame::interpreter_frame_monitor_size() * wordSize;
        // 否则 monitor_block_top 地址向上扩展一个 BasicObjectLock 结构体的大小
        // 因为 monitor_block 在栈上是从低向高使用，而不是从高向低
        __ addptr(rtop, entry_size);
        // loop 结束 =============================
        
        __ bind(entry);
        // rbot: monitorBlock 的底部， rtop: monitorBlock的顶部
        // 由于是从低到高遍历，所以遍历到头就可以停止了
        __ cmpptr(rtop, rbot);
        // 没到头就继续循环
        __ jcc(Assembler::notEqual, loop);
        __ bind(exit);
    }
    // 上面的步骤是从 monitor_block 表中找一个空位，
    // 首个对象会直接遇到 rtop == rbot 的情况
    // 判断 rmon 是否为0
    __ testptr(rmon, rmon);
    // 不为 0 就表示找到了空位
    __ jcc(Assembler::notZero, allocated);
    
    {
        // =============== allocate 空间扩展 ================
        Label entry, loop;
        // 1. compute new pointers          // rsp: old expression stack top
        // monitor_block_bot， BasicObjectLock 表的底部
        __ movptr(rmon, monitor_block_bot); // rmon: old expression stack bottom
        // 把 rsp 向下扩展一个 BasicObjectLock 对象的空间
        __ subptr(rsp, entry_size);         // move expression stack top
        // 第一次产生锁的时候，rmon 和 rsp 的值是一致的，BasicObjectLock 表的底部也下移一个对象位置
        __ subptr(rmon, entry_size);        // move expression stack bottom
        // 将栈顶作为 monitor_block 的顶部
        __ mov(rtop, rsp);                  // set start value for copy loop
        // 产生了新的底部
        __ movptr(monitor_block_bot, rmon); // set new monitor block bottom
        // 可以看到，上面部分只负责扩充空间
        __ jmp(entry);
        // =================================================
        // 2. move expression stack contents
        __ bind(loop);
        __ movptr(rbot, Address(rtop, entry_size)); // load expression stack
                                                    // word from old location
        __ movptr(Address(rtop, 0), rbot);          // and store it at new location
        __ addptr(rtop, wordSize);                  // advance to next word
        __ bind(entry);
        // 如果是第一次出现锁，则 rtop 和 rmon 一定相同
        __ cmpptr(rtop, rmon);                      // check if bottom reached
        // 不同会循环
        __ jcc(Assembler::notEqual, loop);          // if not at bottom then
    }
    
    __ bind(allocated);
    // 让 rbcp 指向下一个字节码
    __ increment(rbcp);
    // 保存对象到空的位置
    __ movptr(Address(rmon, BasicObjectLock::obj_offset_in_bytes()), rax);
    __ lock_object(rmon);
//    __ save_bcp(); 
    movptr(Address(rbp, frame::interpreter_frame_bcp_offset * wordSize), _bcp_register);
    // 检查 stackOverFlow
    __ generate_stack_overflow_check(0);
    // 跳转到下一个字节码
    __ dispatch_next(vtos);
}
```

#### lock_object

```c++
void InterpreterMacroAssembler::lock_object(Register lock_reg) {
    // lock_reg: rsi 寄存器，且记录的是 BasicObjectLock
    // 默认不启用，否则会直接使用重量级锁
    if (UseHeavyMonitors) {
        call_VM(noreg,
            CAST_FROM_FN_PTR(address, InterpreterRuntime::monitorenter),
            lock_reg);
    } else {
        // ================= cmpxchg 进行加锁 ============
        // rcx
        const Register obj_reg = c_rarg3;
        // 让 rcx 记录锁对象的地址
        movptr(obj_reg, Address(lock_reg, obj_offset));
        if (UseBiasedLocking) {
            // 如果启用了偏向锁，则会进入偏向锁流程
            biased_locking_enter(lock_reg, obj_reg, swap_reg, tmp_reg, false, done, &slow_case);
        }
        const Register swap_reg = rax; // Must use rax for cmpxchg instruction
        // 立即数 1 放到 rax 寄存器上
        movl(swap_reg, (int32_t)1);
        // 每个对象的头 8字节 mark word
        // Load (object->mark() | 1) into swap_reg %rax
        // 说白了将 markWord 的最低位设为1
        // 之所要要将最低位设为1，因为期望的是原本无锁，经过操作之后变为了有锁
        // 无锁状态是 01，若已经加锁，则状态是 00，或者重量级锁 10
        // 因此如果原本就是有锁，那么 cmpxchg 必然失败
        // 只有原本是无锁，且 cmpxchg 操作成功，才说明加锁成功
        orptr(swap_reg, Address(obj_reg, oopDesc::mark_offset_in_bytes()));
        
        // _lock 字段的偏移，默认是0
        const int lock_offset = BasicObjectLock::lock_offset_in_bytes ();
        // _displaced_header 字段的偏移，默认是0
        const int mark_offset = lock_offset +
                            BasicLock::displaced_header_offset_in_bytes();
        // 直接先将 markWord 保存到栈上(之前选择好的一个 BasicObjectLock 格子上)
        movptr(Address(lock_reg, mark_offset), swap_reg);
        // 如果是多处理器架构，则增加一个 lock 前缀，
        // 用于保证下一个指令原子化执行
        if (os::is_MP()) lock();
        // 虽然 cmpxchg 是一条指令，但是隐含了两个操作
        // 先从 3缓 读取数据所在的缓存行到 1缓 中
        // 比较读取的数据与 rax 寄存器的值
        // 如果相等，则修改目的地址的值为 lock_reg 的值
        // 以上涉及了对于三缓的两次操作，读和写。
        // 如果不加 lock 前缀，会造成刚读取完值，就被其他核心修改的结果。
        // 此外 lock_reg 是栈上 basicObjectLock 的首地址
        // 下面这个命令的目的就是把锁对象的 mark_word 修改成 basicObjectLock 的首地址
        cmpxchgptr(lock_reg, Address(obj_reg, oopDesc::mark_offset_in_bytes()));
        // 如果上个步骤修改成功了，则标志寄存器会出现0，
        // 然后就可以跳转到 done 处了
        // 然而这只能保证说设置锁标记成功了，并不代表自己拿到锁了！！！
        jcc(Assembler::zero, done);
        // =======================================
        // ==================== 比较并替换失败 ================
        // swap_reg: 由于 cmpxchg 失败，那么 rax 的值会变成最新的 markWord
        // rsp: 栈指针
        // 将 markWord 与 rsp 相减，乍看会觉得莫名其妙，实则是在判断锁重入！！！
        // 因为 cmpxchg 失败，说明其他线程占有了锁，
        // 如果是占有了锁，那么 markWord 的值会变成占有者线程栈上的 basicObjectLock 的首地址
        // 通过比较当前线程 rsp 指针的值，和 basicObjectLock 的首地址，即可判断是否本线程占有了锁
        subptr(swap_reg, rsp);
        const int zero_bits = 7;
        // 补码的值为： 11111111111111111111000000000111
        // 差值与上页的大小，0 的位直接置为0
        andptr(swap_reg, zero_bits - os::vm_page_size());
        // 将结果保存在栈上
        movptr(Address(lock_reg, mark_offset), swap_reg);
        // 如果 swap_reg 的值是0，就跳转到 done
        // 在轻量级锁生效时，尾数的3位是 000
        // 因为如果要满足为0，一是 swap_reg 和 rsp 的差值在一个页大小的范围内
        // 其次锁标记的状态还必须是轻量级锁，也就是 000
        // 另外这里只是快速判断，如果判断成功，则判断锁重入的效率会很高，
        // 判断失败，则被迫调用 vm 的 monitorEnter
        jcc(Assembler::zero, done);
        // 只有偏向锁用到了这个 label
        bind(slow_case);
        // 调用 vm 的 monitorEnter
        call_VM(noreg,
            CAST_FROM_FN_PTR(address, InterpreterRuntime::monitorenter),
            lock_reg);
        
        bind(done);
    }
    
}
```

#### call_VM

```c++
void MacroAssembler::call_VM(Register oop_result,
                            address entry_point,
                            Register arg_1,
                            bool check_exceptions) {
    // oop_result: null
    // entry_point: monitorenter 的vm调用方法
    // arg_1: basicObjectLock 对象的地址， Register rmon = c_rarg1; 且是 c_rarg1 寄存器
    // check_exceptions: false
    Label C, E;
    // 将当前 jmp(E) 的地址压栈
    // 跳转到 C 执行
    call(C, relocInfo::none);
    jmp(E);

    bind(C);
    pass_arg1(this, arg_1);
    // 执行调用
    call_VM_helper(oop_result, entry_point, 1, check_exceptions);
    ret(0);

    bind(E);
}

static void pass_arg1(MacroAssembler* masm, Register arg) {
    // 根据上下文，arg 是 c_rarg1 寄存器
    if (c_rarg1 != arg ) {
        masm->mov(c_rarg1, arg);
    }
}
```

#### call_VM_helper

```c++
void MacroAssembler::call_VM_helper(Register oop_result, address entry_point, int number_of_arguments, bool check_exceptions) {
    // 由于已经将 call_VM 调用之后的返回地址压栈了
    // 所以真实的 rsp 地址应该 + 1
    lea(rax, Address(rsp, wordSize));
    call_VM_base(oop_result, noreg, rax, entry_point, number_of_arguments, check_exceptions);
}

void MacroAssembler::call_VM_base(Register oop_result,
                                  Register java_thread,
                                  Register last_java_sp,
                                  address  entry_point,
                                  int      number_of_arguments,
                                  bool     check_exceptions) {
    // oop_result: null
    // java_thread: noreg
    // last_java_sp: rax (调用 vm 之前的栈地址)
    // entry_point: monitorenter 的 vm 调用
    // number_of_arguments: 1
    // check_exceptions: false
    if (!java_thread->is_valid()) {
        java_thread = r15_thread;
    }
    // c_rarg0: rdi
    mov(c_rarg0, r15_thread);
    // 修改 java 线程对象的 last_java_sp 和 last_java_fp 两个字段
    set_last_Java_frame(java_thread, last_java_sp, rbp, NULL);
    // 调用 vm 的方法
    MacroAssembler::call_VM_leaf_base(entry_point, number_of_arguments);
    // reset last Java frame
    // Only interpreter should have to clear fp
    reset_last_Java_frame(java_thread, true);
}

void MacroAssembler::reset_last_Java_frame(Register java_thread, bool clear_fp) {
    // we must set sp to zero to clear frame
    movptr(Address(java_thread, JavaThread::last_Java_sp_offset()), NULL_WORD);
    if (clear_fp) {
        movptr(Address(java_thread, JavaThread::last_Java_fp_offset()), NULL_WORD);
    }
    movptr(Address(java_thread, JavaThread::last_Java_pc_offset()), NULL_WORD);
}
```

#### call_VM_leaf_base

```c++
void MacroAssembler::call_VM_leaf_base(address entry_point, int num_args) {
    Label L, E;
    // 按理说 rsp 的值是个地址，为啥能和 15 比较大小
    testl(rsp, 15);
    jcc(Assembler::zero, L);
    // 正常流程的话，开辟一个 8 字节的栈空间，用于存储返回地址
    subq(rsp, 8);
    {
        // 调用方法
        call(RuntimeAddress(entry_point));
    }
    // 调用结束恢复栈帧
    addq(rsp, 8);
    jmp(E);
    bind(L);
    {
        call(RuntimeAddress(entry_point));
    }
    bind(E);
}
```

## VM 调用

### 数据结构

```c++
typedef class oopDesc*                            oop;
class Handle {
    oop* _handle;
    oop     obj() const                            {
        return _handle == NULL ? (oop)NULL : *_handle; 
    }
    oop     non_null_obj() const                   {
        return *_handle;
    }
    
    oop     operator () () const                   {
        return obj(); 
    }
    oop     operator -> () const                   {
        // 被重载之后，实际返回的是 oopDesc 结构体
        // 相当于类型转化
        return non_null_obj(); 
    }
};

markOop  oopDesc::mark()      const {
    // as_oop() 返回对象的首地址
    // mark_offset_in_bytes() markWord 的偏移量
    // 总之就是获取 markWord 的包装类 markOop
    return HeapAccess<MO_VOLATILE>::load_at(as_oop(), mark_offset_in_bytes());
}

inline oop        as_oop() const {
    return const_cast<oopDesc*>(this); 
}
```

```c++
class markOopDesc: public oopDesc {
    uintptr_t value() const { return (uintptr_t) this; }
    enum { age_bits                 = 4,
         lock_bits                = 2,
         biased_lock_bits         = 1,
         max_hash_bits            = BitsPerWord - age_bits - lock_bits - biased_lock_bits,
         hash_bits                = max_hash_bits > 31 ? 31 : max_hash_bits,
         cms_bits                 = LP64_ONLY(1) NOT_LP64(0),
         epoch_bits               = 2
    };
    enum { 
        lock_mask                = right_n_bits(lock_bits),
         lock_mask_in_place       = lock_mask << lock_shift,
         // lock_bits: 2
         // biased_lock_bits: 1
         // biased_lock_mask = 0b111
         biased_lock_mask         = right_n_bits(lock_bits + biased_lock_bits),
         biased_lock_mask_in_place= biased_lock_mask << lock_shift,
         biased_lock_bit_in_place = 1 << biased_lock_shift,
         age_mask                 = right_n_bits(age_bits),
         age_mask_in_place        = age_mask << age_shift,
         epoch_mask               = right_n_bits(epoch_bits),
         epoch_mask_in_place      = epoch_mask << epoch_shift,
         cms_mask                 = right_n_bits(cms_bits),
         cms_mask_in_place        = cms_mask << cms_shift
    };
    enum { locked_value             = 0,
         unlocked_value           = 1,
         monitor_value            = 2,
         marked_value             = 3,
         biased_lock_pattern      = 5
    };
    inline intptr_t mask_bits      (intptr_t  x, intptr_t m) {
        return x & m; 
    }
    bool is_neutral()  const { 
        // biased_lock_mask_in_place: 0b111
        // 判断 markWord 后三位的值是否等于 1
        // 也就是说只要末尾为1，就是中性状态，也就是无锁
        return (mask_bits(value(), biased_lock_mask_in_place) == unlocked_value); 
    }
};
```

### monitorenter

```c++
void InterpreterRuntime::monitorenter(JavaThread* thread, BasicObjectLock* elem) {
    // 在栈上分配一个 Handle 对象，持有锁对象的首地址
    Handle h_obj(thread, elem->obj());
    if (UseBiasedLocking) {
        ObjectSynchronizer::fast_enter(h_obj, elem->lock(), true, CHECK);
    } else {
        ObjectSynchronizer::slow_enter(h_obj, elem->lock(), CHECK);
    }
}
```

```c++
void ObjectSynchronizer::slow_enter(Handle obj, BasicLock* lock, TRAPS) {
    markOop mark = obj->mark();
    // 判断 markWord 尾数是否为 1
    if (mark->is_neutral()) {
        // 在栈帧上有个 BasicObjectLock，第一个字段就是 BasicLock
        // 相当于在栈上保存旧的 markWord值
        lock->set_displaced_header(mark);
        // 这里的意思是，尝试将对象头的 markWord 改成 BasicLock 对象的首地址
        if (mark == obj()->cas_set_mark((markOop) lock, mark)) {
            return;
        }
    }
}

markOop oopDesc::cas_set_mark(markOop new_mark, markOop old_mark) {
    // as_oop() + mark_offset_in_bytes() 组成了一个地址，也就是对象的头部
    // 如果该位置的值 == old_mark，则修改为 new_mark
    return HeapAccess<>::atomic_cmpxchg_at(new_mark, as_oop(), mark_offset_in_bytes(), old_mark);
}
```