# 解释执行时方法的生成

```c++
jint Threads::create_vm(JavaVMInitArgs* args, bool* canTryAgain) {
    jint status = init_globals();
}
```

```c++
jint init_globals() {
    interpreter_init();        // before any methods loaded
}

void interpreter_init() {
    Interpreter::initialize();    
}
```

```c++
class AbstractInterpreter: AllStatic {
    static StubQueue* _code;  // the interpreter code (codelets)
};
void TemplateInterpreter::initialize() {
    TemplateTable::initialize();
    int code_size = InterpreterCodeSize;
    _code = new StubQueue(new InterpreterCodeletInterface, code_size, NULL,
                          "Interpreter");
    TemplateInterpreterGenerator g(_code);
}
```

```c++
TemplateInterpreterGenerator::TemplateInterpreterGenerator(StubQueue* _code): AbstractInterpreterGenerator(_code) {
    generate_all();
}

static address    _entry_table[number_of_method_entries];     // entry points for a given method

void TemplateInterpreterGenerator::generate_all() {
//    method_entry(zerolocals)
    {
        CodeletMark cm(_masm, "method entry point (kind = " "zerolocals" ")");
        Interpreter::_entry_table[Interpreter::zerolocals] = generate_method_entry(Interpreter::zerolocals);
        Interpreter::update_cds_entry_table(Interpreter::zerolocals);
    }
}

static address    entry_for_kind(MethodKind k) {
    return _entry_table[k];
}

address TemplateInterpreterGenerator::generate_method_entry(
                                        AbstractInterpreter::MethodKind kind) {
    bool native = false;
    bool synchronized = false;
    address entry_point = NULL;
    if (native) {
    } else {
        entry_point = Interpreter::entry_for_kind(synchronized ? Interpreter::zerolocals_synchronized : Interpreter::zerolocals);
        // 避免重复生成
        if (entry_point == NULL) {
            entry_point = generate_normal_entry(synchronized);
        }
    }
    return entry_point;
}
```

## generate_normal_entry

```c++
static const Register rbcp     = r13;
static const Register rlocals  = r14;

address TemplateInterpreterGenerator::generate_normal_entry(bool synchronized) {
    address entry_point = __ pc();        
    // 方法的常亮信息
    const Address constMethod(rbx, Method::const_offset());
    // 方法的权限标志
    const Address access_flags(rbx, Method::access_flags_offset());
    // 参数数量，在常亮中记录
    const Address size_of_parameters(rdx,
                                   ConstMethod::size_of_parameters_offset());
    // 局部变量表的大小，在常亮中记录
    const Address size_of_locals(rdx, ConstMethod::size_of_locals_offset());
    // rdx 中存储方法常亮信息的地址
    __ movptr(rdx, constMethod);
    // 加载参数数量到 rcx。注（参数个数是 rdx + ConstMethod::size_of_parameters_offset()）
    __ load_unsigned_short(rcx, size_of_parameters);
    // rdx 中存储局部变量表的大小。注（个数是 rdx + ConstMethod::size_of_locals_offset()）
    __ load_unsigned_short(rdx, size_of_locals);
    // 局部变量表大小 - 参数数量 = 可使用的局部变量大小
    // rdx = rdx - rcx  (additional locals)
    __ subl(rdx, rcx);
    
    generate_stack_overflow_check();
    
    // get return address
    __ pop(rax);
    
    // compute beginning of parameters
    // rsp: 栈指针
    // rcx: 参数数量
    // stackElementScale: 局部变量表元素的大小
    // 最终地址是： rsp + rcx * 8 - 8
    __ lea(rlocals, Address(rsp, rcx, Interpreter::stackElementScale(), -wordSize));
    
    // rdx - # of additional locals
    // allocate space for locals
    // explicitly initialize locals
    // 通过压空数据到栈上来占位，用于局部变量表的空间申请
    {
        Label exit, loop;
        __ testl(rdx, rdx);
        // 如果 rdx == 0，跳转到 exit
        __ jcc(Assembler::lessEqual, exit);
        __ bind(loop);
        // 压栈 8 字节，相当于占位
        __ push((int) NULL_WORD);
        // rdx--
        __ decrementl(rdx);
        // 如果 rdx > 0，跳转到 loop
        __ jcc(Assembler::greater, loop);
        __ bind(exit);
    }
    // 生成固定的帧
    generate_fixed_frame(false);
    // 将访问权限标志的地址存到 rax 中 
    __ movl(rax, access_flags);
    {
        // 判断是否是一个 native 方法，当前是普通方法的调用点，不允许执行 native 方法
        Label L;
        __ testl(rax, JVM_ACC_NATIVE);
        __ jcc(Assembler::zero, L);
        __ stop("tried to execute native method as non-native");
        __ bind(L);
    }
    {
        // 不会为抽象方法生成调用点
        Label L;
        __ testl(rax, JVM_ACC_ABSTRACT);
        __ jcc(Assembler::zero, L);
        __ stop("tried to execute abstract method in interpreter");
        __ bind(L);
    }
    const Register thread = r15_thread;
    if (synchronized) {
    } else {
        {
            // 确认一下当前方法没有被 synchronized 修饰
            Label L;
            __ movl(rax, access_flags);
            __ testl(rax, JVM_ACC_SYNCHRONIZED);
            __ jcc(Assembler::zero, L);
            __ stop("method needs synchronization");
            __ bind(L);
        }
    }
    {
        // 没太看懂，monitor_block_top 的值需要是当前 rsp 的值
        Label L;
        const Address monitor_block_top (rbp,
                     frame::interpreter_frame_monitor_block_top_offset * wordSize);
        __ movptr(rax, monitor_block_top);
        __ cmpptr(rax, rsp);
        __ jcc(Assembler::equal, L);
        __ stop("broken stack frame setup in interpreter");
        __ bind(L);
    }
    
    // jvmti support
    __ notify_method_entry();
    
    // 执行下一个指令？
    __ dispatch_next(vtos);
    
    if (inc_counter) {
        if (ProfileInterpreter) {
            __ bind(profile_method);
            __ call_VM(noreg, CAST_FROM_FN_PTR(address, InterpreterRuntime::profile_method));
            __ set_method_data_pointer_for_bcp();
            __ get_method(rbx);
            __ jmp(profile_method_continue);
        }
        __ bind(invocation_counter_overflow);
        generate_counter_overflow(continue_after_compile);
    }
    return entry_point;
}
```

### generate_fixed_frame

| 索引  | 大小  | 名称                  | 作用                   |
|-----|-----|---------------------|----------------------|
| 0   | 8   | save rax            | 保存返回地址               |
| 1   | 8   | save rbp            | 保存栈帧的基址              |
| === | =   | ===                 | ===                  |
| 1   | 8   | save rbcp(r13)      | 保存调用者的 rsp           |
| 2   | 8   | NULL_WORD           | 占位                   |
| 3   | 8   | Method*             | 保存方法对象的地址            |
| 4   | 8   | java mirror         | 方法所在的java class 对象地址 |
| 5   | 8   | method data         | 代码的首地址               |
| 6   | 8   | constant pool cache | 常量池的cache            |
| 7   | 8   | locals pointer      | 局部变量表的地址             |
| 8   | 8   | codes               | 代码地址                 |
| 9   | 8   | rsp                 | 栈底的地址                |

```c++
void TemplateInterpreterGenerator::generate_fixed_frame(bool native_call) {
    //      rax: return address
    //      rbx: Method*
    //      r14/rdi: pointer to locals
    //      r13/rsi: sender sp
    //      rdx: cp cache
    __ push(rax);        // save return address
//    __ enter();          // save old & set new rbp
    -- push(rbp);        // rbp 通常是栈基址
    -- mov(rbp, rsp);    // 这样 rsp 会指向栈帧的起始地址
    // 保存调用者的栈地址（保存被调用者寄存器 r13）
    __ push(rbcp);       // set sender sp
    // 占位
    __ push((int)NULL_WORD); // leave last_sp as null
    // 由于 rbx 是方法对象的基址，所以知道了方法常量信息的偏移之后就可以获取常量信息的指针
    __ movptr(rbcp, Address(rbx, Method::const_offset()));      // get ConstMethod*
    // 将方法常量信息中的代码信息的地址赋值到 r13
    __ lea(rbcp, Address(rbcp, ConstMethod::codes_offset())); // get codebase
    // 保存方法的地址
    __ push(rbx);        // save Method*
    // Get mirror and store it in the frame as GC root for this Method*
    // rdx: cp cache。 rbx：方法的地址
    // rdx 最终存储方法所在 java Class 对象的地址
    __ load_mirror(rdx, rbx);
    // 把 java Class 对象的地址压栈
    __ push(rdx);
    if (ProfileInterpreter) {
        Label method_data_continue;
        // rdx 存储方法数据的地址
        __ movptr(rdx, Address(rbx, in_bytes(Method::method_data_offset())));
        __ testptr(rdx, rdx);
        // 如果 rdx 的值是0，就跳转到 method_data_continue
        __ jcc(Assembler::zero, method_data_continue);
        // 将rdx 设为数据的首地址
        __ addptr(rdx, in_bytes(MethodData::data_offset()));
        __ bind(method_data_continue);
        __ push(rdx);      // set the mdp (method data pointer)
    } else {
        __ push(0);
    }
    // 反复复用 rdx 寄存器
    // 记录 Method 常量对象的地址 
    __ movptr(rdx, Address(rbx, Method::const_offset()));
    // 记录常量的地址
    __ movptr(rdx, Address(rdx, ConstMethod::constants_offset()));
    // 记录缓存的 the cache holding interpreter runtime information
    __ movptr(rdx, Address(rdx, ConstantPool::cache_offset_in_bytes()));
    __ push(rdx); // set constant pool cache
    __ push(rlocals); // set locals pointer
    if (native_call) {
        __ push(0); // no bcp
    } else {
        __ push(rbcp); // set bcp
    }
    __ push(0); // reserve word for pointer to expression stack bottom
    // set expression stack bottom
    __ movptr(Address(rsp, 0), rsp);
}
//region
void MacroAssembler::enter() {
    push(rbp);
    mov(rbp, rsp);
}

void MacroAssembler::load_mirror(Register mirror, Register method, Register tmp) {
    // mirror: rdx (cp cache)。 method: rbx
    // get mirror : java/lang/Class instance mirroring this class
    const int mirror_offset = in_bytes(Klass::java_mirror_offset());
    // rdx 存储常量信息地址
    movptr(mirror, Address(method, Method::const_offset()));
    // rdx 存储常量池地址
    movptr(mirror, Address(mirror, ConstMethod::constants_offset()));
    // rdx 存储 _pool_holder; // the corresponding class
    movptr(mirror, Address(mirror, ConstantPool::pool_holder_offset_in_bytes()));
    // rdx 存储 java 类 Class 对象的地址
    movptr(mirror, Address(mirror, mirror_offset));
    resolve_oop_handle(mirror, tmp);
}
//endregion
```

### dispatch_next

```c++
void InterpreterMacroAssembler::dispatch_next(TosState state, int step, bool generate_poll) {
    // load next bytecode
    // _bcp_register(r13): 目前存储的是 codebase 的地址
    // step 初始是0， 在这里表示索引，用于变址寻址
    // 从指定位置加载一个字节，也就是加载一个字节码到 rbx 寄存器中
    load_unsigned_byte(rbx, Address(_bcp_register, step));
    // 由于 _bcp_register 会存储下一条代码的地址，所以这里需要修改一下寄存器的值
    increment(_bcp_register, step);
    
    dispatch_base(state, Interpreter::dispatch_table(state), true, generate_poll);
}
```

#### increment

```c++
class InterpreterMacroAssembler: public MacroAssembler {
    void increment(Register reg, int value = 1) {
        incrementq(reg, value); 
    }
    
    void MacroAssembler::incrementq(Register reg, int value) {
        if (value == min_jint) { addq(reg, value); return; }
        if (value <  0) { decrementq(reg, -value); return; }
        if (value == 0) {                        ; return; }
        if (value == 1 && UseIncDec) { incq(reg) ; return; }
        /* else */      { addq(reg, value)       ; return; }
    }
};
```

#### dispatch_base

```c++
void InterpreterMacroAssembler::dispatch_base(TosState state,
                                              address* table,
                                              bool verifyoop,
                                              bool generate_poll) {
    Label no_safepoint, dispatch;
    bind(no_safepoint);
    // 将转发表的地址存到 rscratch1(r10) 中
    lea(rscratch1, ExternalAddress((address)table));
    bind(dispatch);
    // rbx 存储了字节码（字节码枚举的值）
    // Address::times_8 用于表示单个字节码偏移占用的空间
    // rscratch1 + (rbx * Address::times_8) 
    // 组成的新地址就是一个字节码对应的native 代码对应的位置
    // 跳转到字节码对应的代码的起始位置
    jmp(Address(rscratch1, rbx, Address::times_8));
}
```

## 字节码执行


执行下一个字节码之前，寄存器的状态

| 寄存器  | jvm 别名    | 状态               |
|------|-----------|------------------|
| rbx  |           | 字节码的值            |
| rbp  |           | 方法栈帧的基址          |
| r13  | rbcp      | 下一个字节码的地址(方法中)   |
| r14  | rlocals   | 局部变量表的地址         |
| ===  | =====     | ====             |
| r10  | rscratch1 | 字节码 native 代码的起始 |
| rsp  |           | 目前指向了方法栈帧的底部     |
| rdx  |           | 方法内常量池的地址        |
| rcx  |           | 参数的个数            |

### 字节码的尾部

每个字节码的尾部，都会填充一段代码，用于跳转到下一个字节码。对应的方法是 dispatch_next

```c++
void TemplateInterpreterGenerator::generate_and_dispatch(Template* t, TosState tos_out) {
    int step = 0;
    if (!t->does_dispatch()) {
        // 所谓的 step 就是字节码的长度
        step = t->is_wide() ?
                Bytecodes::wide_length_for(t->bytecode()): 
                Bytecodes::length_for(t->bytecode());
    }
    t->generate(_masm);
    __ dispatch_epilog(tos_out, step);
}
void InterpreterMacroAssembler::dispatch_epilog(TosState state, int step) {
    dispatch_next(state, step);
}

void InterpreterMacroAssembler::dispatch_next(TosState state, int step, bool generate_poll) {
    // load next bytecode
    // _bcp_register(r13): 目前存储的是 codebase 的地址，且为当前字节码的首地址
    // step 是当前字节码指令的长度
    // rbx 中得到的就是下一个字节码的起始地址
    load_unsigned_byte(rbx, Address(_bcp_register, step));
    // 由于 _bcp_register 会存储下一条代码的地址，所以这里需要修改一下寄存器的值
    // 最终 bcp 会记录下一个字节码的起始地址
    increment(_bcp_register, step);
    // 跳转到下一条指令执行
    dispatch_base(state, Interpreter::dispatch_table(state), true, generate_poll);
}
```

### iconst

```c++
void TemplateTable::iconst(int value) {
    if (value == 0) {
        __ xorl(rax, rax);
    } else {
        __ movl(rax, value);
    }
}
```

### dup

```c++
void TemplateTable::dup() {
    // 加载栈上一个数据到 rax中，数据的地址是 rsp + 0
    __ load_ptr(0, rax);
    // 再将 rax 中的值压栈
    __ push_ptr(rax);
    // stack: ..., a, a
}

void InterpreterMacroAssembler::load_ptr(int n, Register val) {
    movptr(val, Address(rsp, Interpreter::expr_offset_in_bytes(n)));
}
```

### iload & istore

```c++
void TemplateTable::iload(int n) {
    // 将 局部变量表 n 号 slot 的值保存到 rax 中
    __ movptr(rax, iaddress(n));
}
static inline Address iaddress(int n) {
    // rlocals: 局部变量表的基址
    // 后面的参数是 n 号 slot 对应的偏移
    return Address(rlocals, Interpreter::local_offset_in_bytes(n));
}

```

```c++
void TemplateTable::istore() {
    locals_index(rbx);
    // 将 rax 存到 slot index 对应位置
    // slot index 是从字节码的位置取出来的
    __ movl(iaddress(rbx), rax);   
}
void TemplateTable::locals_index(Register reg, int offset) {
    // bcp 当前字节码的地址（Method 中的字节码）
    // 将字节码的值存到 rbx 寄存器中
    __ load_unsigned_byte(reg, at_bcp(offset));
    // 对寄存器求补码
    __ negptr(reg);
}
static inline Address iaddress(Register r) {
    // r(rbx) 中存的局部变量表的 slot index
    // 返回 slot index 对应的地址
    return Address(rlocals, r, Address::times_ptr);
}
```


### iadd

```c++
void TemplateTable::iop2(Operation op) {
    switch (op) {
        case add  :                    
            // 出栈一个值到 rdx 中
            __ pop_i(rdx);
            // 将 rax 中的值和 rdx 的值相加
            __ addl (rax, rdx); 
            break;
        case sub  : 
            // 明显看出 rax 是操作数栈的顶
            // 先把栈顶保存到  rdx 中
            __ movl(rdx, rax); 
            // 弹出栈顶的值到 rax 中
            __ pop_i(rax);
            // 相减并保存到 rax 中
            __ subl (rax, rdx); 
            break;
    }
}
```

### ireturn

```c++
void TemplateTable::_return(TosState state) {
    if (SafepointMechanism::uses_thread_local_poll() && _desc->bytecode() != Bytecodes::_return_register_finalizer) {
        // 安全点检查
        Label no_safepoint;
        // r15_thread 中存储了当前线程对象的地址
        // polling_page_offset 当前的 _polling_page 地址
        // SafepointMechanism::poll_bit() = 8 == 1000
        __ testb(Address(r15_thread, Thread::polling_page_offset()), 
                 SafepointMechanism::poll_bit());
        // 如果相等，说明没有进入安全点，就跳转到 no_safepoint
        __ jcc(Assembler::zero, no_safepoint);
        // 将当前的状态压栈
        __ push(state);
        // 调用 vm 的方法 at_safepoint
        __ call_VM(noreg, CAST_FROM_FN_PTR(address,
                                    InterpreterRuntime::at_safepoint));
        // 出栈
        __ pop(state);
        __ bind(no_safepoint);
    }
    if (state == itos) {
        // 返回值是 int，所以需要对高4字节清0
        __ narrow(rax);
    }
    // rbcp 存储的是当前(方法中)字节码(ireturn)的首地址
    __ remove_activation(state, rbcp);
    // 跳转到某个地方
    __ jmp(rbcp);
}
```

```c++
void InterpreterMacroAssembler::remove_activation(
        TosState state,
        Register ret_addr,
        bool throw_monitor_exception,
        bool install_monitor_exception,
        bool notify_jvmdi) {
    Label unlocked;
    bind(no_unlock);
    // rbp 栈帧的基址， interpreter_frame_sender_sp 调用者的栈地址
    // rbx : 记录调用者的栈地址
    movptr(rbx, Address(rbp, frame::interpreter_frame_sender_sp_offset * wordSize));
    leave();
    // 弹出栈数据到 rbcp 对应寄存器
    pop(ret_addr);
    // rsp指针指向调用者的栈指针
    mov(rsp, rbx);
}
```

```c++
void MacroAssembler::call_VM(Register oop_result,
                             address entry_point,
                             bool check_exceptions) {
    Label C, E;
    // 请注意这行代码，这是一个 call指令，所以会做两个事情
    // 1. 将当前的下一条指令的地址，也就是 rip 的值压栈
    // 2. 跳转到 C 的位置执行代码
    call(C, relocInfo::none);
    // 当 call返回时，也就是执行完 ret(0) 之后，会继续执行下面的 jmp(E)
    jmp(E);

    bind(C);
    call_VM_helper(oop_result, entry_point, 0, check_exceptions);
    // 这条指令的作用是：
    // 1. 从当前栈中弹出一个值放入 rip 寄存器
    // 2. 执行 rip 处的代码
    ret(0);

    bind(E);
}

void MacroAssembler::call_VM_helper(Register oop_result, address entry_point, int number_of_arguments, bool check_exceptions) {
    // We've pushed one address, correct last_Java_sp
    // 此时栈顶的数据是一个执行 本方法后的返回地址
    // rsp + wordSize 的效果是指向返回地址之前的地址
    // 将改地址放入 rax 寄存器中
    lea(rax, Address(rsp, wordSize));
    
    call_VM_base(oop_result, noreg, rax, entry_point, number_of_arguments, check_exceptions);
}

void MacroAssembler::call_VM_base(Register oop_result,
                                  Register java_thread,
                                  Register last_java_sp,
                                  address  entry_point,
                                  int      number_of_arguments,
                                  bool     check_exceptions) {
    if (!java_thread->is_valid()) {
        java_thread = r15_thread;
    }
    if (!last_java_sp->is_valid()) {
        // last_java_sp = rax 
    }
    // 将线程对象的地址作为参数1
    mov(c_rarg0, r15_thread);
    // java_thread: 当前线程对象的地址 
    // last_java_sp: 就是当前 rsp 的地址
    // rbp: 栈帧的基址
    set_last_Java_frame(java_thread, last_java_sp, rbp, NULL);
}

void MacroAssembler::set_last_Java_frame(Register java_thread,
                                         Register last_java_sp,
                                         Register last_java_fp,
                                         address  last_java_pc) {
    // last_java_fp： 也就是 rbp 的值，栈帧的基址
    if (last_java_fp->is_valid()) {
        // 将栈帧的基址存储到线程对象的 _last_java_fp 字段
        movptr(Address(java_thread, JavaThread::last_Java_fp_offset()), last_java_fp);
    }
    // last_java_sp: 也就是当前栈顶的值
    // 将栈顶的地址存储到线程对象的 _last_java_sp 字段
    movptr(Address(java_thread, JavaThread::last_Java_sp_offset()), last_java_sp);
}
```

### invokeSpecial

```c++
void TemplateTable::invokespecial(int byte_no) {
    // get f1 Method*
    // rbx 中会存储方法信息的地址，所以这里应该就是在加载地址到 rbx 中
    prepare_invoke(byte_no, rbx, noreg,  rcx); 
    // do the call
    __ profile_call(rax);
    __ profile_arguments_type(rax, rbx, rbcp, false);
    __ jump_from_interpreted(rbx, rax);             
}

void TemplateTable::prepare_invoke(int byte_no,
                                   Register method,  // linked method (or i-klass)
                                   Register index,   // itable index, MethodType, etc.
                                   Register recv,    // if caller wants to see it
                                   Register flags    // if caller wants to test it
                                   ) {
    // method: rbx    
    // index: none
    // recv: rcx
    // flags: none
    // bcp 指向方法字节码序列中当前字节码的地址
    const bool load_receiver       = (recv  != noreg);
    if (flags == noreg)  flags = rdx;
    __ save_bcp();
    
    load_invoke_cp_cache_entry(byte_no, method, index, flags, is_invokevirtual, false, is_invokedynamic);
    
    if (load_receiver) {
        // 将 flag 信息存到 recv 中
        __ movl(recv, flags);
        // flag 中某些位表示参数个数
        __ andl(recv, ConstantPoolCacheEntry::parameter_size_mask);
        const int no_return_pc_pushed_yet = -1;  // argument slot correction before we push return address
        const int receiver_is_at_end      = -1;  // back off one slot to get receiver
        Address recv_addr = __ argument_address(recv, no_return_pc_pushed_yet + receiver_is_at_end);
        __ movptr(recv, recv_addr);
    }
    // compute return type
    __ shrl(flags, ConstantPoolCacheEntry::tos_state_shift);
    {
        const address table_addr = (address) Interpreter::invoke_return_entry_table_for(code);
        ExternalAddress table(table_addr);
        __ lea(rscratch1, table);
        __ movptr(flags, Address(rscratch1, flags, Address::times_ptr));
    }
    __ push(flags);
}

void InterpreterMacroAssembler::jump_from_interpreted(Register method, Register temp) {
//    prepare_to_jump_from_interpreted();
    // set sender sp
    lea(_bcp_register, Address(rsp, wordSize));
    // record last_sp
    movptr(Address(rbp, frame::interpreter_frame_last_sp_offset * wordSize), _bcp_register);
    // 跳转到对应方法执行，执行的是方法的 entry 代码
    jmp(Address(method, Method::from_interpreted_offset()));
}
```

```c++
void TemplateTable::load_invoke_cp_cache_entry(int byte_no,
                                               Register method,
                                               Register itable_index,
                                               Register flags,
                                               bool is_invokevirtual,
                                               bool is_invokevfinal, /*unused*/
                                               bool is_invokedynamic) {
    // method: rbx
    // itable_index: none
    // flags: none
    const Register cache = rcx;
    const Register index = rdx;
    const int method_offset = in_bytes(
                        ConstantPoolCache::base_offset() +
                          ((byte_no == f2_byte)
                           ? ConstantPoolCacheEntry::f2_offset()
                           : ConstantPoolCacheEntry::f1_offset()));
    size_t index_size = (is_invokedynamic ? sizeof(u4) : sizeof(u2));
    // 对方法进行解析，并缓存
    resolve_cache_and_index(byte_no, cache, index, index_size);
    // 从缓存中加载方法信息
    __ movptr(method, Address(cache, index, Address::times_ptr, method_offset));
    if (itable_index != noreg) {
    }
    __ movl(flags, Address(cache, index, Address::times_ptr, flags_offset));
}
```

```c++
class InterpreterMacroAssembler: public MacroAssembler {
    void save_bcp() {
        // 将 bcp 的值保存到栈帧指定位置上
        movptr(Address(rbp, frame::interpreter_frame_bcp_offset * wordSize), _bcp_register);
    }
};
```


## 工具方法

### lea

```c++
void Assembler::lea(Register dst, Address src) {
    leaq(dst, src);
}

void Assembler::leaq(Register dst, Address src) {
    emit_operand(dst, src);
}

void Assembler::emit_operand(Register reg, Address adr,
                             int rip_relative_correction) {
    emit_operand(reg, adr._base, adr._index, adr._scale, adr._disp,
               adr._rspec,
               rip_relative_correction);
}

void Assembler::emit_operand(Register reg, Register base, Register index,
                             Address::ScaleFactor scale, int disp,
                             RelocationHolder const& rspec,
                             int rip_relative_correction) {
    // base = rsp
    if (base->is_valid()) {
        // index = rcx
        if (index->is_valid()) {
            // [base + index*scale + imm8]
        }
    }
}
```

### link method

```c++
void Method::link_method(const methodHandle& h_method, TRAPS) {
    if (is_shared()) {
        address entry = Interpreter::entry_for_cds_method(h_method);
    }
    if (!is_shared()) {
        address entry = Interpreter::entry_for_method(h_method);
        set_interpreter_entry(entry);
    }
    (void) make_adapters(h_method, CHECK);
}
static address    _cds_entry_table[number_of_method_entries]; // entry points for methods in the CDS archive
static address entry_for_cds_method(const methodHandle& m) {
    MethodKind k = method_kind(m);
    return _cds_entry_table[k];
}

static address    entry_for_method(const methodHandle& m)     {
    return entry_for_kind(method_kind(m)); 
}

address Method::make_adapters(const methodHandle& mh, TRAPS) {
    AdapterHandlerEntry* adapter = AdapterHandlerLibrary::get_adapter(mh);
    if (mh->is_shared()) {
    } else {
        mh->set_adapter_entry(adapter);
        mh->_from_compiled_entry = adapter->get_c2i_entry();
    }
    return adapter->get_c2i_entry();
}
```

```c++
AbstractInterpreter::MethodKind AbstractInterpreter::method_kind(const methodHandle& m) {
    // Note: for now: zero locals for all non-empty methods
    return zerolocals;
}

static address    _entry_table[number_of_method_entries];     // entry points for a given method
static address    entry_for_kind(MethodKind k)                {
    return _entry_table[k]; 
}
```

#### 调用

遍历一个类的所有方法，并进行链接

```c++
void InstanceKlass::link_methods(TRAPS) {
    int len = methods()->length();
    for (int i = len-1; i >= 0; i--) {
        methodHandle m(THREAD, methods()->at(i));
        m->link_method(m, CHECK);
    }
}
```

