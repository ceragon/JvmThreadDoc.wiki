# 解释执行

## 寄存器基础

### X86_64 寄存器

| 标号   | 作用      |
|------|---------|
| rax  | 返回值     |
| rbx  | 被调用者保存  |
| rcx  | 第4个参数   |
| rdx  | 第3个参数   |
| rsi  | 第2个参数   |
| rdi  | 第1个参数   |
| rbp  | 被调用者保存  |
| rsp  | 栈指针     |
| r8   | 第5个参数   |
| r9   | 第6个参数   |
| r10  | 调用者保存   |
| r11  | 调用者保存   |
| r12  | 被调用者保存  |
| r13  | 被调用者保存  |
| r14  | 被调用者保存  |
| r15  | 被调用者保存  |

### JVM 定义的寄存器作用

| 标号  | 作用      | c 名称    | jvm名称        | jvm作用                 | 编号  |
|-----|---------|---------|--------------|-----------------------|-----|
| rsp | 栈寄存器    |         |              |                       | 4   |
| rsi | 第2个参数   | c_rarg1 | j_rarg0      | 参数0                   | 6   |
| rdx | 第3个参数   | c_rarg2 | j_rarg1      | 参数1                   | 2   |
| rcx | 第4个参数   | c_rarg3 | j_rarg2      | 参数2                   | 1   |
| r8  | 第5个参数   | c_rarg4 | j_rarg3      | 参数3                   | 8   |
| r9  | 第6个参数   | c_rarg5 | j_rarg4      | 参数4                   | 9   |
| rdi | 第1个参数   | c_rarg0 | j_rarg5      | 参数5                   | 7   |
| rbp | 被调用者保存  |         |              | 存储栈帧的起始地址             | 5   |
| r10 | 调用者保存   |         | rscratch1    |                       | 10  |
| r11 | 调用者保存   |         | rscratch2    |                       | 11  |
| r12 | 被调用者保存  |         | r12_heapbase |                       | 12  |
| r13 | 被调用者保存  |         | bcp          | 解释执行的返回地址             | 13  |
| r13 | 被调用者保存  |         | locals       | 存储局部变量表的地址            | 14  |
| r15 | 被调用者保存  |         | r15_thread   | 存储当前线程的JavaThread对象地址 | 15  |

## 解释执行的栈帧结构

```c++
enum {
    interpreter_frame_sender_sp_offset               = -1,
    // -2
    interpreter_frame_last_sp_offset                 = interpreter_frame_sender_sp_offset - 1,
    // -3
    interpreter_frame_method_offset                  = interpreter_frame_last_sp_offset - 1,
    // -4
    interpreter_frame_mirror_offset                  = interpreter_frame_method_offset - 1,
    // -5
    interpreter_frame_mdp_offset                     = interpreter_frame_mirror_offset - 1,
    // -6
    interpreter_frame_cache_offset                   = interpreter_frame_mdp_offset - 1,
    // -7
    interpreter_frame_locals_offset                  = interpreter_frame_cache_offset - 1,
    // -8
    interpreter_frame_bcp_offset                     = interpreter_frame_locals_offset - 1,
};
```

## 常用操作

### 寄存器变址寻址

```c++
class Address {
    Register         _base;
    int              _disp;
    Address(Register base, ByteSize disp)
    : _base(base),
      _index(noreg),
      _xmmindex(xnoreg),
      _scale(no_scale),
      _disp(in_bytes(disp)),
      _isxmmindex(false){
    }
};
inline int      in_bytes(ByteSize x)  { return x._size; }
```

### movptr

作用是生成 movq 指令的机器码

```c++
void MacroAssembler::movptr(Address dst, Register src) {
    movq(dst, src);
}

void Assembler::movq(Address dst, Register src) {
    emit_operand(src, dst);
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
    // 以设置 JavaThread -> _anchor -> _last_Java_sp 为例
    // reg 是 last_java_sp 所在的寄存器，或者是 rsp 寄存器
    // base 是 r15 寄存器，存储了 JavaThread 对象的首地址
    // disp 是 _last_Java_sp 字段在 JavaThread 对象中的偏移字节值
    
    // 假设 reg==rsp，则 encode(reg) = 4，regenc = 32 = 0x20
    
    int regenc = encode(reg) << 3;
    // 假设 base = r15，则 encode(base) = 15-8 =7， baseenc = 7
    int baseenc = base->is_valid() ? encode(base) : 0;
    if (base->is_valid()) {
        if (index->is_valid()) {
        } else if (base == rsp || base == r12) {
            // base 是 r15
        } else {
            // [base + disp8]
            // [01 reg base] disp8
            // 0x40 | 0x20 | 0x07 == 0x67 == 0110_0111
            // 将 0110_0111 赋值给 _end
            emit_int8(0x40 | regenc | baseenc);
            // 将偏移量赋值到 _end
            emit_int8(disp & 0xFF);
        }
    }
}
```

```c++
class AbstractAssembler : public ResourceObj  {
    void emit_int8(int8_t x) {
        code_section()->emit_int8(x); 
    }
};

class CodeSection {
    address     _start;           // first byte of contents (instructions)
    address     _end;             // current end address
    // 效果是将 x 赋值到 _end 指向的地方，同时 _end 指针 +1
    void emit_int8 (int8_t x)  {
        // 将 x 的值赋值给 _end 指向的地址
        *((int8_t*)end()) = x;
        // 此时将 _end 的值+1
        set_end(end() + sizeof(int8_t)); 
    }
    address end() const { 
        return _end; 
    }
    void set_end(address pc)       {
       _end = pc; 
    }
};
```

### 寄存器编号

```c++
class RegisterImpl: public AbstractRegisterImpl {
    int   encoding() const { return (intptr_t)this; }
};

static int encode(Register r) {
    // 寄存器的编号
    int enc = r->encoding();
    // 超过8 也就是 r8 
    if (enc >= 8) {
        enc -= 8;
    }
    return enc;
}
```

### lea

```c++
void MacroAssembler::lea(Register dst, AddressLiteral src) {
    mov_literal64(dst, (intptr_t)src.target(), src.rspec());
}
```

## 更新栈指针到线程对象

### 线程对象地址在 R15 中

```c++
void MacroAssembler::set_last_Java_frame(Register last_java_sp,
                                         Register last_java_fp,
                                         address  last_java_pc) {
    if (!last_java_sp->is_valid()) {
        // 不指定的话，默认 last_java_sp 就是 rsp 的值
        last_java_sp = rsp;
    }
    if (last_java_fp->is_valid()) {
        // 将 last_java_fp 对应寄存器的值，存储到线程对象的 _last_java_fp 字段中
        movptr(Address(r15_thread, JavaThread::last_Java_fp_offset()),
               last_java_fp);
    }
    if (last_java_pc != NULL) {
        // 下面的逻辑之所还得用到 lea，是因为:
        // 最终目的不是将 last_java_pc 指针指向的值存到线程的 _last_java_pc 字段中，
        // 而是将 last_java_pc 指针本身
        // 这就涉及将 last_java_pc 这个地址变成一个立即数，而只有 lea 操作才能将地址变为立即数
        
        // java_pc 记录了指定线程对象的 _last_java_pc 字段的地址
        Address java_pc(r15_thread,
                    JavaThread::frame_anchor_offset() + JavaFrameAnchor::last_Java_pc_offset());
        // lea 的作用是，将 last_java_pc 指针本身存到 rscratch1 对应的寄存器中
        // 也就是说，rscratch1 存储的是 last_java_pc 指针 
        lea(rscratch1, InternalAddress(last_java_pc));
        // 将 rscratch1 寄存器的值赋值到 _last_java_pc 字段的位置
        movptr(java_pc, rscratch1);
    }
    // Address 的作用是变址寻址，用于记录 _last_Java_sp 字段的地址
    // movptr 的作用是，把寄存器里的值复制到 Address 对应的内存位置
    movptr(Address(r15_thread, JavaThread::last_Java_sp_offset()), last_java_sp);
}
```

```c++
class InternalAddress: public AddressLiteral {
    InternalAddress(address target) : AddressLiteral(target, relocInfo::internal_word_type) {
    }
};

class AddressLiteral {
    RelocationHolder _rspec;
    address          _target;
    
};

AddressLiteral::AddressLiteral(address target, relocInfo::relocType rtype) {
    _target = target;
    switch (rtype) {
        case relocInfo::internal_word_type:
        _rspec = internal_word_Relocation::spec(target);
        break;
    }
}
```

### 线程对象的地址不固定

```c++
void MacroAssembler::set_last_Java_frame(Register java_thread,
                                         Register last_java_sp,
                                         Register last_java_fp,
                                         address  last_java_pc) {
    if (!java_thread->is_valid()) {
        java_thread = rdi;
        get_thread(java_thread);
    }
    if (!last_java_sp->is_valid()) {
        last_java_sp = rsp;
    }
    if (last_java_fp->is_valid()) {
        movptr(Address(java_thread, JavaThread::last_Java_fp_offset()), last_java_fp);
    }
    if (last_java_pc != NULL) {
        lea(Address(java_thread,
                 JavaThread::frame_anchor_offset() + JavaFrameAnchor::last_Java_pc_offset()),
                InternalAddress(last_java_pc));
    }
    movptr(Address(java_thread, JavaThread::last_Java_sp_offset()), last_java_sp);
}
```

## 解释执行 call_VM_base

下面的方法会修改java线程的 last_java_sp，而这个值会用于 jstack 指令中线程栈的信息。
因此我认为java的方法调用都必须调用该方法(解释执行)。

```c++
void InterpreterMacroAssembler::call_VM_base(Register oop_result,
                                             Register java_thread,
                                             Register last_java_sp,
                                             address  entry_point,
                                             int      number_of_arguments,
                                             bool     check_exceptions) {
    // 保存 r13 的值到栈上，因为 r13 是被调用者保存
    save_bcp();
    {
        // label L 的代码段
        Label L;
        // 判断一下栈帧里的 last_sp 位置是否没有值
        cmpptr(Address(rbp, frame::interpreter_frame_last_sp_offset * wordSize), (int32_t)NULL_WORD);
        // 没有值就跳转到 L 的位置
        jcc(Assembler::equal, L);
        // 有值就执行终止
        stop("InterpreterMacroAssembler::call_VM_base:"
         " last_sp != NULL");
        bind(L); // 这里是 L 的位置
    }
    MacroAssembler::call_VM_base(oop_result, noreg, last_java_sp,
                               entry_point, number_of_arguments,
                               check_exceptions);
    // 还原 r13 的值
    restore_bcp();
    // 还原 r14 的值
    restore_locals();
}
```

```c++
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
        last_java_sp = rsp;
    }
    // push java thread (becomes first argument of C function)
    // 将 线程对象的地址存到 rdi 寄存器中
    mov(c_rarg0, r15_thread);
    // rbp 对应 last_java_fp， last_java_pc 是空
    set_last_Java_frame(java_thread, last_java_sp, rbp, NULL);
    // 执行方法调用
    MacroAssembler::call_VM_leaf_base(entry_point, number_of_arguments);
    // rax 压栈 （rax 存了返回值）
    push(rax);
    { 
        // 这个代码块是在检查线程调用的安全性
        Label L;
        // call to Thread::current()
        get_thread(rax);
        // 比较当前的 java_thread 和 rax(Thread::current()) 是否一致
        cmpptr(java_thread, rax);
        // 如果一致跳转到 L 执行
        jcc(Assembler::equal, L);
        // 如果不一致，则执行失败
        STOP("MacroAssembler::call_VM_base: rdi not callee saved?");
        bind(L);
    }
    // 还原 rax 的值，因为 rax 存了上面方法调用的返回值
    pop(rax);
    // 重置 _last_java_sp，_last_java_fp，_last_java_pc
    reset_last_Java_frame(java_thread, true);
    
    // 弹出栈
    check_and_handle_popframe(java_thread);
    // 过早返回
    check_and_handle_earlyret(java_thread);
    
    if (check_exceptions) {
        // 检查是否产生了异常
        // 是否有异常的标志是存在了线程对象的 _pending_exception 字段，该字段不为空表示有异常
        cmpptr(Address(java_thread, Thread::pending_exception_offset()), (int32_t) NULL_WORD);
        Label ok;
        // 为空表示没有异常
        jcc(Assembler::equal, ok);
        // 根据异常表决定跳转的目标位置
        jump(RuntimeAddress(StubRoutines::forward_exception_entry()));
        bind(ok);
    }
    // oop_result
    if (oop_result->is_valid()) {
        get_vm_result(oop_result, java_thread);
    }
}
```

### bcp && locals

```c++
class InterpreterMacroAssembler: public MacroAssembler {
    Register _bcp_register; // register that contains the bcp
    InterpreterMacroAssembler(CodeBuffer* code) : MacroAssembler(code),
            _locals_register(r14),
            _bcp_register(r13) {
    }
    void save_bcp() {
        // rbp 是当前栈帧的基址
        // frame::interpreter_frame_bcp_offset 是 -8
        // wordSize 在64位系统中是 8，对应 8 字节
        // 这里变址是负数，因为栈是从高地址向低地址增长的
        // 所以这里就是把 r13 的值存到栈对应的位置
        movptr(Address(rbp, frame::interpreter_frame_bcp_offset * wordSize), _bcp_register);
    }
    
    void restore_bcp() {
        // 把栈空间上保存的值恢复到 bcp 对应的寄存器上 r13
        movptr(_bcp_register, Address(rbp, frame::interpreter_frame_bcp_offset * wordSize));
    }
    
    void restore_locals() {
        // 将栈空间上局部变量表的地址值恢复到 locals 对应的寄存器上 r14
        movptr(_locals_register, Address(rbp, frame::interpreter_frame_locals_offset * wordSize));
    }
};
```

### call_VM_leaf_base

```c++
void InterpreterMacroAssembler::call_VM_leaf_base(address entry_point,
                                                  int number_of_arguments) {
    {
        Label L;
        // 比较一下栈帧的 frame_last_sp 位置是否为空
        cmpptr(Address(rbp, frame::interpreter_frame_last_sp_offset * wordSize), (int32_t)NULL_WORD);
        // 为空就跳转到 L 处执行
        jcc(Assembler::equal, L);
        stop("InterpreterMacroAssembler::call_VM_leaf_base:"
             " last_sp != NULL");
        bind(L);
    }
    MacroAssembler::call_VM_leaf_base(entry_point, number_of_arguments);
}

void MacroAssembler::call_VM_leaf_base(address entry_point, int num_args) {
    Label L, E;
    // Align stack if necessary
    testl(rsp, 15);
    jcc(Assembler::zero, L);
    subq(rsp, 8);
    {
        call(RuntimeAddress(entry_point));
    }
    addq(rsp, 8);
    jmp(E);
    bind(L);
    {
        call(RuntimeAddress(entry_point));
    }
    bind(E);
}
// 用于生成 call 的机器码
void MacroAssembler::call(AddressLiteral entry) {
    if (reachable(entry)) {    
        Assembler::call_literal(entry.target(), entry.rspec());
    } else {
        lea(rscratch1, entry);
        Assembler::call(rscratch1);
    }
}
```


### get_vm_result

```c++
void MacroAssembler::get_vm_result(Register oop_result, Register java_thread) {
    // 线程对象的 _vm_result 字段存储了 vm 的执行结果
    // _vm_result : oop result is GC-preserved
    // 将 _vm_result 的值存到 oop_result 对应的寄存器上
    movptr(oop_result, Address(java_thread, JavaThread::vm_result_offset()));
    // 将 _vm_result 的值置为空
    movptr(Address(java_thread, JavaThread::vm_result_offset()), NULL_WORD);
}
```

## 证明方法调用会执行 call_VM_base 

以 invoke_special 字节码为例，执行调用之前，会调用 call_vm_base 方法，提前设置 last_java_sp

```c++
void TemplateTable::invokespecial(int byte_no) {
    prepare_invoke(byte_no, rbx, noreg,  // get f1 Method*
                 rcx);  // get receiver also for null check
}

void TemplateTable::prepare_invoke(int byte_no,
                                   Register method,  // linked method (or i-klass)
                                   Register index,   // itable index, MethodType, etc.
                                   Register recv,    // if caller wants to see it
                                   Register flags    // if caller wants to test it
                                   ) {
    const Bytecodes::Code code = bytecode();
    const bool is_invokespecial    = code == Bytecodes::_invokespecial;
    load_invoke_cp_cache_entry(byte_no, method, index, flags, is_invokevirtual, false, is_invokedynamic);
}

void TemplateTable::load_invoke_cp_cache_entry(int byte_no,
                                               Register method,
                                               Register itable_index,
                                               Register flags,
                                               bool is_invokevirtual,
                                               bool is_invokevfinal, /*unused*/
                                               bool is_invokedynamic) {
    const Register cache = rcx;
    const Register index = rdx;
    size_t index_size = (is_invokedynamic ? sizeof(u4) : sizeof(u2));
    resolve_cache_and_index(byte_no, cache, index, index_size);
}

void TemplateTable::resolve_cache_and_index(int byte_no,
                                            Register Rcache,
                                            Register index,
                                            size_t index_size) {
    address entry = CAST_FROM_FN_PTR(address, InterpreterRuntime::resolve_from_cache);
    __ movl(temp, code);
    __ call_VM(noreg, entry, temp);
}
```

```c++
void MacroAssembler::call_VM(Register oop_result,
                             address entry_point,
                             Register arg_1,
                             bool check_exceptions) {
    call_VM_helper(oop_result, entry_point, 1, check_exceptions);
}

void MacroAssembler::call_VM_helper(Register oop_result, address entry_point, int number_of_arguments, bool check_exceptions) {
    call_VM_base(oop_result, noreg, rax, entry_point, number_of_arguments, check_exceptions);
}
```

### resolve_from_cache

```c++
void InterpreterRuntime::resolve_from_cache(JavaThread* thread, Bytecodes::Code bytecode) {
    switch (bytecode) {
        case Bytecodes::_invokespecial:
            resolve_invoke(thread, bytecode);
            break;
    }
}

void InterpreterRuntime::resolve_invoke(JavaThread* thread, Bytecodes::Code bytecode) {
    LastFrameAccessor last_frame(thread);
    if (bytecode == Bytecodes::_invokevirtual || bytecode == Bytecodes::_invokeinterface ||
            bytecode == Bytecodes::_invokespecial) {
        methodHandle m(thread, last_frame.method());
        Bytecode_invoke call(m, last_frame.bci());
        Symbol* signature = call.signature();
        receiver = Handle(thread, last_frame.callee_receiver(signature));
    }
    
}
```

