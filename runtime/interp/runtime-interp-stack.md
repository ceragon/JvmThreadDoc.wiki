# 解释执行的栈结构

## 普通方法栈结构

| 索引  | 大小  | 名称                  | 作用                          |
|-----|-----|---------------------|-----------------------------|
| 0   | 8   | save rax            | 保存返回地址                      |
| 1   | 8   | save rbp            | 保存栈帧的基址                     |
| === | =   | ===                 | ===                         |
| 1   | 8   | save rbcp(r13)      | 保存调用者的 rsp，产生方法调用那一刻时的 rsp  |
| 2   | 8   | NULL_WORD           | 占位 (last_sp)                       |
| 3   | 8   | Method*             | (Method) 保存方法对象的地址          |
| 4   | 8   | java mirror         | 方法所在的java class 对象地址        |
| 5   | 8   | method data         | (Method->MethodData) 代码的首地址 |
| 6   | 8   | constant pool cache | 常量池的cache                   |
| 7   | 8   | locals pointer      | 局部变量表的地址                    |
| 8   | 8   | codes               | 代码地址                        |
| 9   | 8   | rsp                 | 栈底的地址                       |

### 定义

```c++
enum {
    pc_return_offset                                 =  0,
    // All frames
    link_offset                                      =  0,
    return_addr_offset                               =  1,
    // non-interpreter frames
    sender_sp_offset                                 =  2,

    // Interpreter frames
    interpreter_frame_result_handler_offset          =  3, // for native calls only
    interpreter_frame_oop_temp_offset                =  2, // for native calls only

    interpreter_frame_sender_sp_offset               = -1,
    // outgoing sp before a call to an invoked method
    interpreter_frame_last_sp_offset                 = interpreter_frame_sender_sp_offset - 1,
    interpreter_frame_method_offset                  = interpreter_frame_last_sp_offset - 1,
    interpreter_frame_mirror_offset                  = interpreter_frame_method_offset - 1,
    interpreter_frame_mdp_offset                     = interpreter_frame_mirror_offset - 1,
    interpreter_frame_cache_offset                   = interpreter_frame_mdp_offset - 1,
    interpreter_frame_locals_offset                  = interpreter_frame_cache_offset - 1,
    interpreter_frame_bcp_offset                     = interpreter_frame_locals_offset - 1,
    interpreter_frame_initial_sp_offset              = interpreter_frame_bcp_offset - 1,

    interpreter_frame_monitor_block_top_offset       = interpreter_frame_initial_sp_offset,
    interpreter_frame_monitor_block_bottom_offset    = interpreter_frame_initial_sp_offset,
    entry_frame_call_wrapper_offset                  =  2
};
```

## 栈帧涉及的对象

没有列出全部，只是一部分数据结构

### Method

```c++
class Method : public Metadata {
    // 方法的只读数据
    ConstMethod*      _constMethod;
    MethodData*       _method_data;
    MethodCounters*   _method_counters;
    AccessFlags       _access_flags;
    
};
```

### Method->ConstMethod

```c++
class ConstMethod : public MetaspaceObj {
    ConstantPool*     _constants;
    u2                _max_stack;
    u2                _max_locals;
    u2                _size_of_parameters;
};
```

### Method->ConstMethod->ConstantPool

```c++
class ConstantPool : public Metadata {
    Array<u1>*           _tags;
    ConstantPoolCache*   _cache;
    InstanceKlass*       _pool_holder;
    Array<u2>*           _operands;
    int                  _length; // number of elements in the array
};
```

```c++
class ConstantPoolCacheEntry {
    volatile intx     _flags;    // flags
};
```

### Method->MethodData

```c++
class MethodData : public Metadata {
    int _data_size;
    // Beginning of the data entries
    intptr_t _data[1];
};
```

### InstanceKlass

```c++
class InstanceKlass: public Klass {
    Annotations*    _annotations;
    PackageEntry*   _package_entry;
    Klass* volatile _array_klasses;
    ConstantPool* _constants;
};
```

## 逐步解析方法执行过程的栈变化

发生调用时的栈结构

| 序号  | 名称             | 作用                                                 |
|-----|----------------|----------------------------------------------------|
| 0   | rbp            | 栈帧基址                                               |
| -2  | last sp        | 进行方法调用的时候，需要存储调用之前的 rsp 的值                         |
| -8  | bcp            | 发生方法调用的时候，用于存储方法字节码序列中产生调用字节码的首地址，例如 invokeSpecial |
|     | parameters     | 为调用下一个方法准备的参数，同时作为下一个方法局部变量表的起始                    |
|     | return address | 方法结束时，会跳转到该地址执行，这里也相当于方法的出口(相较于入口)代码               |


### 弹出返回地址

| 序号  | 名称           | 作用                                                 |
|-----|--------------|----------------------------------------------------|
| 0   | rbp          | 栈帧基址                                               |
| -2  | last sp      | 进行方法调用的时候，需要存储调用之前的 rsp 的值                         |
| -8  | bcp          | 发生方法调用的时候，用于存储方法字节码序列中产生调用字节码的首地址，例如 invokeSpecial |
|     | parameters   | 为调用下一个方法准备的参数，和局部变量表                               |

```c++
address TemplateInterpreterGenerator::generate_normal_entry(bool synchronized) {
    __ pop(rax);
}
```

### 局部变量表扩张

| 序号  | 名称         | 作用                                                 |
|-----|------------|----------------------------------------------------|
| 0   | rbp        | 栈帧基址                                               |
| -2  | last sp    | 进行方法调用的时候，需要存储调用之前的 rsp 的值                         |
| -8  | bcp        | 发生方法调用的时候，用于存储方法字节码序列中产生调用字节码的首地址，例如 invokeSpecial |
|     | parameters | 为调用下一个方法准备的参数，和局部变量表                               |
|     | locals     | 额外的局部变量表空间                                         |

```c++
address TemplateInterpreterGenerator::generate_normal_entry(bool synchronized) {
    // 方法对象的基址在 rbx 中
    const Address constMethod(rbx, Method::const_offset());
    // 将方法常量信息地址加载到 rdx 中
    __ movptr(rdx, constMethod);
    const Address size_of_parameters(rdx, ConstMethod::size_of_parameters_offset());
    // 将方法常量信息中的参数个数加载到 rcx 中
    __ load_unsigned_short(rcx, size_of_parameters);
    const Address size_of_locals(rdx, ConstMethod::size_of_locals_offset());
    // 加载局部变量表的大小到 rdx 中
    __ load_unsigned_short(rdx, size_of_locals);
    // rdx = rdx - rcx。也就是局部变量表大小 - 参数个数
    // rdx: 额外的局部变量表大小
    __ subl(rdx, rcx); 
    {
        Label exit, loop;
        __ testl(rdx, rdx);
        // 如果rdx变成了0，说明没有额外个数了
        __ jcc(Assembler::lessEqual, exit); // do nothing if rdx <= 0
        __ bind(loop);
        // 压入一个空数据到栈上，用于扩充局部变量表
        __ push((int) NULL_WORD); // initialize local variables
        // rdx--
        __ decrementl(rdx); // until everything initialized
        // 只要还为证书，就跳转到 loop 处
        __ jcc(Assembler::greater, loop);
        __ bind(exit);
    }
}
```

### 栈帧的头部

| 序号   | 名称                  | 作用                                                 |
|------|---------------------|----------------------------------------------------|
| 0    | save rbp            | 上一个方法的栈帧基址                                         |
| -2   | last sp             | 进行方法调用的时候，需要存储调用之前的 rsp 的值，指向parameters 尾部         |
| -8   | bcp                 | 发生方法调用的时候，用于存储方法字节码序列中产生调用字节码的首地址，例如 invokeSpecial |
|      | parameters          | 为调用下一个方法准备的参数，和局部变量表                               |
|      | locals              | 额外的局部变量表空间                                         |
|      | return address      | 方法结束时，会跳转到该地址执行，这里也相当于方法的出口(相较于入口)代码               |
| ===  | =======             | ================ 新方法开始 ===================         |
| 0    | save rbp            | 保存上面方法的栈帧基址                                        |
| -1   | save sender_sp      | 调用者的 sp，实际指向的是 parameters 的尾地址                     |
| -2   | last_sp             | 预留了 last sp 的位置，调用方法之前会修改这个值                       |
| -3   | method*             | 方法对象的首地址                                           |
| -4   | mirror*             | 方法对象在堆中的实例，Class 对象                                |
| -5   | mdp                 | 方法数据的指针，也就是字节码序列                                   |
| -6   | constant pool cache | 常量池缓存的首地址                                          |
| -7   | locals pointer      | 局部变量表的指针, 指向 parameters 的首地址                       |
| -8   | byte code pointer   | 方法中字节码的序列的首地址                                      |
| -9   | stack bottom        | 栈的底部                                               |


```c++
address TemplateInterpreterGenerator::generate_normal_entry(bool synchronized) {
    generate_fixed_frame(false);
}

void TemplateInterpreterGenerator::generate_fixed_frame(bool native_call) {
    __ push(rax);        // save return address
//    __ enter();          // save old & set new rbp
    push(rbp);
    mov(rbp, rsp);
    
    __ push(rbcp);        // set sender sp
    __ push((int)NULL_WORD); // leave last_sp as null
    
    __ movptr(rbcp, Address(rbx, Method::const_offset()));      // get ConstMethod*
    __ lea(rbcp, Address(rbcp, ConstMethod::codes_offset())); // get codebase
    
    __ push(rbx);        // save Method*
    
    __ load_mirror(rdx, rbx);
    __ push(rdx);
    // 方法常量地址
    __ movptr(rdx, Address(rbx, Method::const_offset()));
    // 常量池地址
    __ movptr(rdx, Address(rdx, ConstMethod::constants_offset()));
    // 常量池 cache 地址
    __ movptr(rdx, Address(rdx, ConstantPool::cache_offset_in_bytes()));
    __ push(rdx); // set constant pool cache
    __ push(rlocals); // set locals pointer
    
    __ push(rbcp);
    
    __ push(0); // reserve word for pointer to expression stack bottom
    __ movptr(Address(rsp, 0), rsp); // set expression stack bottom
}
```

## 逐步解析方法调用过程的栈变化

只会贴出改变栈空间的指令

```c++
void TemplateTable::invokespecial(int byte_no) {
    prepare_invoke(byte_no, rbx, noreg,  // get f1 Method*
                 rcx);  // get receiver also for null check    
                 
}
```

### 修改 bcp

| 序号  | 名称  | 作用                                                 |
|-----|-----|----------------------------------------------------|
| 0   | rbp | 栈帧基址                                               |
| -8  | bcp | 发生方法调用的时候，用于存储方法字节码序列中产生调用字节码的首地址，例如 invokeSpecial |
| 0   | rbp | 下一个方法的栈帧基址                                         |

先追溯一下 _bcp_register 的赋值

```c++
void TemplateInterpreterGenerator::generate_and_dispatch(Template* t, TosState tos_out) {
    int step = 0;
    if (!t->does_dispatch()) {
        // 计算字节码的长度
        step = t->is_wide() ? 
                Bytecodes::wide_length_for(t->bytecode()) 
                : Bytecodes::length_for(t->bytecode());
    }
    // 生成字节码对应 native code
    t->generate(_masm);
    __ dispatch_epilog(tos_out, step);
}
void InterpreterMacroAssembler::dispatch_epilog(TosState state, int step) {
    dispatch_next(state, step);
}
void InterpreterMacroAssembler::dispatch_next(TosState state, int step, bool generate_poll) {
    // _bcp_register：方法中当前执行的字节码首地址
    // step: 当前字节码的大小
    // _bcp_register: 变为下一个字节码的首地址
    increment(_bcp_register, step);
}
```

下面是修改栈数据的地方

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
    //  __ save_bcp();
    // _bcp_register: r13
    // 将方法中当前字节码的首地址存到栈空间的指定问题
    movptr(Address(rbp, frame::interpreter_frame_bcp_offset * wordSize), _bcp_register);
}
```

### 保存返回地址

| 序号  | 名称             | 作用                                   |
|-----|----------------|--------------------------------------|
| 0   | rbp            | 栈帧基址                                 |
|     | return address | 方法结束时，会跳转到该地址执行，这里也相当于方法的出口(相较于入口)代码 |
| 0   | rbp            | 下一个方法的栈帧基址                           |

```c++
void TemplateTable::invokespecial(int byte_no) {
    prepare_invoke(byte_no, rbx, noreg,  // get f1 Method*
                 rcx);  // get receiver also for null check
}
const int LogBytesPerInt     = 2;
const int LogBitsPerByte     = 3;
// 5
const int LogBitsPerInt      = LogBitsPerByte + LogBytesPerInt;
// 1 << 5 == 32
const int BitsPerInt         = 1 << LogBitsPerInt;
enum {
    tos_state_bits             = 4,
    // 32 - 4 = 28
    tos_state_shift            = BitsPerInt - tos_state_bits,
};
void TemplateTable::prepare_invoke(int byte_no,
                                   Register method,  // linked method (or i-klass)
                                   Register index,   // itable index, MethodType, etc.
                                   Register recv,    // if caller wants to see it
                                   Register flags    // if caller wants to test it
                                   ) {
    if (flags == noreg)  flags = rdx;
    // 加载常量池中的 flags 
    load_invoke_cp_cache_entry(byte_no, method, index, flags, is_invokevirtual, false, is_invokedynamic);
    // flags 右移 28 位
    __ shrl(flags, ConstantPoolCacheEntry::tos_state_shift);
    {
        // 获取 return_entry_table 的地址
        const address table_addr = (address) Interpreter::invoke_return_entry_table_for(code);
        ExternalAddress table(table_addr);
        // 把地址加载到 rscratch1 中
        __ lea(rscratch1, table)
        // flags = [rscratch1 + (flags * Address::times_ptr)]
        __ movptr(flags, Address(rscratch1, flags, Address::times_ptr));
    }
    // push return address
    __ push(flags);
}


```

#### flags 的由来

```text
Constant pool:
    #2 = Class              #25            // Test
    #4 = Methodref          #2.#26         // Test.print2:()V
    #9 = Utf8               ()V
    #21 = Utf8               print2
    #25 = Utf8               Test
    #26 = NameAndType        #21:#9         // print2:()V
invokevirtual #4                  // Method print2:()V
```

```c++
void TemplateTable::load_invoke_cp_cache_entry(int byte_no,
                                               Register method,
                                               Register itable_index,
                                               Register flags,
                                               bool is_invokevirtual,
                                               bool is_invokevfinal, /*unused*/
                                               bool is_invokedynamic) {
    const Register cache = rcx;
    const Register index = rdx;
    // 常量池有两个部分组成， cache 和 cacheEntry
    // 计算出 flags 所在的偏移
    const int flags_offset = in_bytes(ConstantPoolCache::base_offset() +
                                    ConstantPoolCacheEntry::flags_offset());
    // invokeSpecial 是 u2
    size_t index_size = (is_invokedynamic ? sizeof(u4) : sizeof(u2));
    // 处理了 cache 的赋值
    resolve_cache_and_index(byte_no, cache, index, index_size);
    // cache: 常量池缓存的地址
    // index: 字节码指令后面的值，例如例子中的 #4。但会在上一步左移2位
    // flags:  (cache + index*3 + flags_offset) 地址对应的值
    // 看不懂变址寻址的结果，姑且认为是常量池里的 flags 吧
    __ movl(flags, Address(cache, index, Address::times_ptr, flags_offset));
}

```

#### cache和index 的由来

```c++
void TemplateTable::resolve_cache_and_index(int byte_no,
                                            Register Rcache,
                                            Register index,
                                            size_t index_size) {
    __ get_cache_and_index_and_bytecode_at_bcp(Rcache, index, temp, byte_no, 1, index_size);
}

void InterpreterMacroAssembler::get_cache_and_index_and_bytecode_at_bcp(Register cache,
                                                                        Register index,
                                                                        Register bytecode,
                                                                        int byte_no,
                                                                        int bcp_offset,
                                                                        size_t index_size) {
    get_cache_and_index_at_bcp(cache, index, bcp_offset, index_size);
}
void InterpreterMacroAssembler::get_cache_and_index_at_bcp(Register cache,
                                                           Register index,
                                                           int bcp_offset,
                                                           size_t index_size) {
    // index = 字节码后面的参数
    get_cache_index_at_bcp(index, bcp_offset, index_size);
    // rbp: 当前的栈基址
    // cache: 常量池缓存的地址
    movptr(cache, Address(rbp, frame::interpreter_frame_cache_offset * wordSize));
    // index: 左移两位
    shll(index, 2);
}

void InterpreterMacroAssembler::get_cache_index_at_bcp(Register index,
                                                       int bcp_offset,
                                                       size_t index_size) {
    if (index_size == sizeof(u2)) {
        // invokeSpecial
        // 结合上下文，bcp_offset 是 1
        // index = (_bcp_register + 1) 地址里的值
        // 如上面的示例中， index=#4
        load_unsigned_short(index, Address(_bcp_register, bcp_offset));
    }
}
```

#### return_entry_table

```c++
address* TemplateInterpreter::invoke_return_entry_table_for(Bytecodes::Code code) {
    switch (code) {
        case Bytecodes::_invokespecial:
        return Interpreter::invoke_return_entry_table();
    }
}

```

```c++
class TemplateInterpreter: public AbstractInterpreter {
    static address _invoke_return_entry[number_of_return_addrs];           // for invokestatic, invokespecial, invokevirtual return entries
    static address*   invoke_return_entry_table()                 {
        return _invoke_return_entry; 
    }
};
```

下面是方法的出口代码

```c++
address TemplateInterpreterGenerator::generate_return_entry_for(TosState state, int step, size_t index_size) {
    address entry = __ pc();
    // 还原调用者的 rsp 寄存器
    __ movptr(rsp, Address(rbp, frame::interpreter_frame_last_sp_offset * wordSize));
    // 置空
    __ movptr(Address(rbp, frame::interpreter_frame_last_sp_offset * wordSize), (int32_t)NULL_WORD);
    
//    __ restore_bcp();
    // 还原 bcp 
    movptr(_bcp_register, Address(rbp, frame::interpreter_frame_bcp_offset * wordSize));
//    __ restore_locals();
    // 还原局部变量表的地址
    movptr(_locals_register, Address(rbp, frame::interpreter_frame_locals_offset * wordSize));
    
    const Register cache = rbx;
    const Register index = rcx;
    // bcp : 目前bcp 的值还存储的是 invoke 指令的首地址
    // cache: 是常量池缓存地址
    // index: 最终会得到字节码后面的第一个参数值
    __ get_cache_and_index_at_bcp(cache, index, 1, index_size);
    const Register flags = cache;
    // 主要是为了拿到调用方法的信息
    __ movl(flags, Address(cache, index, Address::times_ptr, ConstantPoolCache::base_offset() + ConstantPoolCacheEntry::flags_offset()));
    // 获取方法的参数数量
    __ andl(flags, ConstantPoolCacheEntry::parameter_size_mask);
    // rsp = rsp + (flags * Interpreter::stackElementScale()) 
    // 可以翻译为，为了调用这个方法，在调用者的操作数栈上开辟了一些空间，现在需要回收了。
    __ lea(rsp, Address(rsp, flags, Interpreter::stackElementScale()));
    // 跳转到下一条字节码指令
    __ dispatch_next(state, step);
    return entry;
}
```

### 保存 last_sp

| 序号  | 名称             | 作用                                            |
|-----|----------------|-----------------------------------------------|
| 0   | rbp            | 栈帧基址                                          |
| -2  | last sp        | 进行方法调用的时候，需要存储调用之前的 rsp 的值                    |
|     | parameters     | 为调用下一个方法准备的参数                                 |
|     | return address | 方法结束时，会跳转到该地址执行，这里也相当于方法的出口(相较于入口)代码          |

```c++
void TemplateTable::invokespecial(int byte_no) {
    __ jump_from_interpreted(rbx, rax);
}

void InterpreterMacroAssembler::jump_from_interpreted(Register method, Register temp) {
    prepare_to_jump_from_interpreted();
}

void InterpreterMacroAssembler::prepare_to_jump_from_interpreted() {
    // 由于此时 return 地址已经压栈，所以 rsp + wordSize 刚好等于 parameters 的尾部
    // 将当前 parameters 的地址置入 _bcp_register
    lea(_bcp_register, Address(rsp, wordSize));
    // 将 rsp 的值保存到栈上指定位置
    movptr(Address(rbp, frame::interpreter_frame_last_sp_offset * wordSize), _bcp_register);
}
```

### 调用总结

| 序号  | 名称                    | 作用                                                 |
|-----|-----------------------|----------------------------------------------------|
| 0   | rbp                   | 栈帧基址                                               |
| -2  | last sp               | 进行方法调用的时候，需要存储调用之前的 rsp 的值                         |
| -8  | bcp                   | 发生方法调用的时候，用于存储方法字节码序列中产生调用字节码的首地址，例如 invokeSpecial |
|     | locals and parameters | 为调用下一个方法准备的参数，和局部变量表                               |
|     | return address        | 方法结束时，会跳转到该地址执行，这里也相当于方法的出口(相较于入口)代码               |
| 0   | rbp                   | 下一个方法的栈帧基址                                         |