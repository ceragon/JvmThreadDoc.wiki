# 解释执行 invoke virtual

## 结构体

```c++
class ConstantPoolCacheEntry {
    volatile intx     _indices;  // constant pool index & rewrite bytecodes
    Metadata* volatile   _f1;       // entry specific metadata field
    volatile intx        _f2;       // entry specific int/metadata field
    volatile intx     _flags;    // flags
};
```

## 主体代码

```c++
void TemplateTable::invokevirtual(int byte_no) {
    prepare_invoke(byte_no,
                 rbx,    // method or vtable index
                 noreg,  // unused itable index
                 rcx, rdx); // recv, flags
    // rbx: index, 调用方法的基址
    // rcx: receiver, 调用者对象的 this 指针
    // rdx: flags, 调用方法的 flags 参数
    invokevirtual_helper(rbx, rcx, rdx);
}
```

## prepare_invoke

```c++
void TemplateTable::prepare_invoke(int byte_no,
                                   Register method,  // linked method (or i-klass)
                                   Register index,   // itable index, MethodType, etc.
                                   Register recv,    // if caller wants to see it
                                   Register flags    // if caller wants to test it
                                   ) {
    const bool is_invokevirtual    = code == Bytecodes::_invokevirtual;
    // recv: rcx
    const bool load_receiver       = (recv  != noreg);
    // flags: rdx
    const bool save_flags          = (flags != noreg);
    // 保存当前字节码指令的首地址到栈上
    __ save_bcp();
    // index: noreg
    // method: rbx， 方法的基址
    // flags: rdx, 方法的参数（private, final 等）
    load_invoke_cp_cache_entry(byte_no, method, index, flags, is_invokevirtual, false, is_invokedynamic);
    if (load_receiver) {
        // recv: rcx
        // flags: rdx
        __ movl(recv, flags);
        // parameter_size_mask: 0b1111_1111
        // recv: 得到方法的参数数量
        __ andl(recv, ConstantPoolCacheEntry::parameter_size_mask);
        const int no_return_pc_pushed_yet = -1;  // argument slot correction before we push return address
        const int receiver_is_at_end      = -1;  // back off one slot to get receiver
        // 假设有一个方法 public void sayHello(String word);
        // 调用该方法之前，需要先把 this 压栈，再把 word 压栈
        // recv_addr: 最终会得到 this 参数的地址
        Address recv_addr = __ argument_address(recv, no_return_pc_pushed_yet + receiver_is_at_end);
        // recv： rcx，存储了 this 对象的地址
        __ movptr(recv, recv_addr);
        // 检查对象非空
        __ verify_oop(recv);
    }
    if (save_flags) {
        // rbcp: r13
        __ movl(rbcp, flags);
    }
    // compute return type
    __ shrl(flags, ConstantPoolCacheEntry::tos_state_shift);
    {
        // return entry table 的地址
        const address table_addr = (address) Interpreter::invoke_return_entry_table_for(code);
        ExternalAddress table(table_addr);
        // rscratch1: r10
        // 将返回地址表保存到 rscratch1
        __ lea(rscratch1, table);
        // return 代码的地址到 rdx 中
        __ movptr(flags, Address(rscratch1, flags, Address::times_ptr));
    }
    // 返回地址压栈
    __ push(flags);
    if (save_flags) {
        // 还原 flags 的值， rdx
        __ movl(flags, rbcp);
        // 还原当前字节码的首地址到 r13 中
        __ restore_bcp();
    }
}
```

### load_invoke_cp_cache_entry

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
    // index_size = u2，也就是 short
    size_t index_size = (is_invokedynamic ? sizeof(u4) : sizeof(u2));
    // byte_no: u2
    // cache: 常量池的基址
    // index: Methodref 的索引
    resolve_cache_and_index(byte_no, cache, index, index_size);
    
    const int method_offset = in_bytes(
                    ConstantPoolCache::base_offset() +
                      ((byte_no == f2_byte)
                       ? ConstantPoolCacheEntry::f2_offset()
                       : ConstantPoolCacheEntry::f1_offset()));
    // method: rbx
    // 根据 index 获取对应方法在常量池中的基址
    // 根据上下文，由于是 invokeVirtual，所以 f2 存的是 vtable_index
    __ movptr(method, Address(cache, index, Address::times_ptr, method_offset));
    
    // itable_index = noreg
    if (itable_index != noreg) {
        // 不执行
    }
    
    const int flags_offset = in_bytes(ConstantPoolCache::base_offset() +
                                    ConstantPoolCacheEntry::flags_offset());
    // 获取方法的 flags 值（例如 private, final 等）
    __ movl(flags, Address(cache, index, Address::times_ptr, flags_offset));
}
```

#### resolve_cache_and_index

```c++
void TemplateTable::resolve_cache_and_index(int byte_no,
                                            Register Rcache,
                                            Register index,
                                            size_t index_size) {
    // Rcache: rcx
    // index: rdx
    const Register temp = rbx;
    Bytecodes::Code code = bytecode();
    // index_size: u2
    __ get_cache_and_index_and_bytecode_at_bcp(Rcache, index, temp, byte_no, 1, index_size);
    // Rcache: 常量池的基址
    // index: Methodref 常量的索引
    // temp: 如果 index 对应的类已经完成了解析，那么某些标志位会变成字节码的值
    
    // 判断 temp 是否是 invokevirtual
    __ cmpl(temp, code);
    // 相等的话跳转到 resolved
    __ jcc(Assembler::equal, resolved);
    // TODO: 解析类
    address entry = CAST_FROM_FN_PTR(address, InterpreterRuntime::resolve_from_cache);
    __ movl(temp, code);
    __ call_VM(noreg, entry, temp);
    __ get_cache_and_index_at_bcp(Rcache, index, 1, index_size);
    
    __ bind(resolved);
}
```

#### get_cache_and_index_and_bytecode_at_bcp

```c++
void InterpreterMacroAssembler::get_cache_and_index_and_bytecode_at_bcp(Register cache,
                                                                        Register index,
                                                                        Register bytecode,
                                                                        int byte_no,
                                                                        int bcp_offset,
                                                                        size_t index_size) {
    //  #6 = Methodref          #4.#38         // javap/Test.testHello:()V
    
    // cache: rcx
    // index: rdx
    // bcp_offset: 1
    // index_size: u2
    get_cache_and_index_at_bcp(cache, index, bcp_offset, index_size);
    // bytecode: rbx
    // cache: 常量池的基址
    // index: 常量表的索引，例如 #6
    // times_ptr: 值是3
    // 将 index 对应的那个方法在常量池中的基址赋值到 rbx 中
    movl(bytecode, Address(cache, index, Address::times_ptr, 
                           ConstantPoolCache::base_offset() + ConstantPoolCacheEntry::indices_offset()));
    // 偏移数量, BitsPerByte == 0b1000 == 8;
    // byte_no: f2_byte = 2
    // shift_count = (1 + 2) * 8 = 24;
    const int shift_count = (1 + byte_no) * BitsPerByte;
    // 将地址右移 24位，
    shrl(bytecode, shift_count);
    // bytecode_1_mask: 0xFF
    // bytecode: 应该是 #4 的值
    andl(bytecode, ConstantPoolCacheEntry::bytecode_1_mask);
}

void InterpreterMacroAssembler::get_cache_and_index_at_bcp(Register cache,
                                                           Register index,
                                                           int bcp_offset,
                                                           size_t index_size) {
    // index: rdx
    // bcp_offset: 1
    // index_size: u2
    // 调用之后，index 将变成一个常量表的索引 (实际是上调用方法的常量信息)
    get_cache_index_at_bcp(index, bcp_offset, index_size);
    // 从栈上获取常量池的基址
    movptr(cache, Address(rbp, frame::interpreter_frame_cache_offset * wordSize));
    // index的值左移两位
    shll(index, 2);
}

void InterpreterMacroAssembler::get_cache_index_at_bcp(Register index,
                                                       int bcp_offset,
                                                       size_t index_size) {
    if (index_size == sizeof(u2)) {
        // index: rdx
        // _bcp_register: 当前字节码的首地址
        // bcp_offset: 字节码第一个参数的偏移量
        // 取出第一个参数，使用 load 是因为希望取出的值是无符号的 short，但是要放入一个8字节的寄存器里，于是高位需要补0
        load_unsigned_short(index, Address(_bcp_register, bcp_offset));
    }
}
```

#### get_cache_and_index_at_bcp

```c++
void InterpreterMacroAssembler::get_cache_and_index_at_bcp(Register cache,
                                                           Register index,
                                                           int bcp_offset,
                                                           size_t index_size) {
    get_cache_index_at_bcp(index, bcp_offset, index_size);
    movptr(cache, Address(rbp, frame::interpreter_frame_cache_offset * wordSize));
    shll(index, 2);
}

void InterpreterMacroAssembler::get_cache_index_at_bcp(Register index,
                                                       int bcp_offset,
                                                       size_t index_size) {
    if (index_size == sizeof(u2)) {
        load_unsigned_short(index, Address(_bcp_register, bcp_offset));
    }
}
```

### argument_address

```c++
Address MacroAssembler::argument_address(RegisterOrConstant arg_slot,
                                         int extra_slot_offset) {
    Register             scale_reg    = noreg;
    Address::ScaleFactor scale_factor = Address::no_scale;
    scale_reg    = arg_slot.as_register();
    // stackElementSize: 8 字节
    int stackElementSize = Interpreter::stackElementSize;
    // scale_factor: 3，表示 2的3次方
    scale_factor = Address::times(stackElementSize);
    // extra_slot_offset: -2
    // offset = 8 * -2 = -16
    int offset = Interpreter::expr_offset_in_bytes(extra_slot_offset+0);
    // offset += 8 == -8
    offset += wordSize;
    // scale_reg: 参数数量
    // scale_factor: 3
    // offset: -8
    return Address(rsp, scale_reg, scale_factor, offset);
}
```

### invoke_return_entry_table_for

```c++
address* TemplateInterpreter::invoke_return_entry_table_for(Bytecodes::Code code) {
    switch (code) {
        case Bytecodes::_invokevirtual:
            return Interpreter::invoke_return_entry_table();
    }
}

class TemplateInterpreter: public AbstractInterpreter {
    static address _invoke_return_entry[number_of_return_addrs];
    static address*   invoke_return_entry_table()                 {
        return _invoke_return_entry; 
    }
};
```

## invokevirtual_helper

```c++
void TemplateTable::invokevirtual_helper(Register index,
                                         Register recv,
                                         Register flags) {
    Label notFinal;
    // 方法的flags 保存到 rax 中 (也就是操作数栈顶)
    __ movl(rax, flags);
    // flags 中有没有 final 标记
    __ andl(rax, (1 << ConstantPoolCacheEntry::is_vfinal_shift));
    // 没有说明不是 final 方法
    __ jcc(Assembler::zero, notFinal);
    
    // 说明以下是 final 的方法流程
    const Register method = index;  // method must be rbx
    // 调用者的 this 指针
    __ null_check(recv);
    // 先跳过 profile
    __ profile_final_call(rax);
    __ profile_arguments_type(rax, method, rbcp, true);
    // 跳转到方法入口执行
    __ jump_from_interpreted(method, rax);
    
    // 不是 final 的方法
    __ bind(notFinal);
    // get receiver klass
    __ null_check(recv, oopDesc::klass_offset_in_bytes());
    // this 对象的 class 信息地址保存到 rax 中
    __ load_klass(rax, recv);
    // profile this call
    __ profile_virtual_call(rax, rlocals, rdx);
    // get target Method* & entry point
    __ lookup_virtual_method(rax, index, method);
    __ profile_called_method(method, rdx, rbcp);

    __ profile_arguments_type(rdx, method, rbcp, true);
    __ jump_from_interpreted(method, rdx);
}
```

### jump_from_interpreted

```c++
void InterpreterMacroAssembler::jump_from_interpreted(Register method, Register temp) {
    prepare_to_jump_from_interpreted();
    jmp(Address(method, Method::from_interpreted_offset()));
}
```

### load_klass

```c++
void MacroAssembler::load_klass(Register dst, Register src) {
    // src: 调用者 this 指针
    // 对象的 8字节偏移处存储的是对象的 class 信息地址
    movptr(dst, Address(src, oopDesc::klass_offset_in_bytes()));
}
```

### lookup_virtual_method

```c++
class InstanceKlass: public Klass {
    static int header_size()            {
        return sizeof(InstanceKlass)/wordSize; 
    }
};

ByteSize Klass::vtable_start_offset() {
    return in_ByteSize(InstanceKlass::header_size() * wordSize);
}
```

```c++
class vtableEntry {
    Method* _method;
    static int method_offset_in_bytes() {
        return offset_of(vtableEntry, _method); 
    }
};
```

```c++
void MacroAssembler::lookup_virtual_method(Register recv_klass,
                                           RegisterOrConstant vtable_index,
                                           Register method_result) {
    // recv_klass: rax， this 的 class 信息地址
    // vtable_index: rbx, 目标虚方法的地址
    // method_result: rbx, 真正的方法地址
    // InstanceKlass 的大小
    const int base = in_bytes(Klass::vtable_start_offset());
    // recv_klass: this 对象的 class 地址
    // vtable_index: 虚拟表的索引
    Address vtable_entry_addr(recv_klass,
                            vtable_index, Address::times_ptr,
                            base + vtableEntry::method_offset_in_bytes());
    // method_result: 目标方法的地址
    movptr(method_result, vtable_entry_addr);
}
```

## VM 调用

### resolve_from_cache

```c++
void InterpreterRuntime::resolve_from_cache(JavaThread* thread, Bytecodes::Code bytecode) {
    switch (bytecode) {
        case Bytecodes::_invokevirtual:
            resolve_invoke(thread, bytecode);
            break;
    }
}

void InterpreterRuntime::resolve_invoke(JavaThread* thread, Bytecodes::Code bytecode) {
    Thread* THREAD = thread;
    // 线程最后一帧的信息
    LastFrameAccessor last_frame(thread);
    Handle receiver(thread, NULL);
    if (bytecode == Bytecodes::_invokevirtual) {
        // 保存最后一帧的方法信息
        methodHandle m(thread, last_frame.method());
        // bci 方法中字节码的首地址
        Bytecode_invoke call(m, last_frame.bci());
        Symbol* signature = call.signature();
        // receiver 调用者信息
        receiver = Handle(thread, last_frame.callee_receiver(signature));
    }
    CallInfo info;
    constantPoolHandle pool(thread, last_frame.method()->constants());
    {
        LinkResolver::resolve_invoke(info, receiver, pool,
                                 last_frame.get_index_u2_cpcache(bytecode), bytecode, CHECK);
    }
    ConstantPoolCacheEntry* cp_cache_entry = last_frame.cache_entry();
    if (cp_cache_entry->is_resolved(bytecode)) return;
    switch (info.call_kind()) {
        case CallInfo::direct_call:
            cp_cache_entry->set_direct_call(
              bytecode,
              info.resolved_method(),
              sender->is_interface());
            break;
        case CallInfo::vtable_call:
            cp_cache_entry->set_vtable_call(
              bytecode,
              info.resolved_method(),
              info.vtable_index());
            break;
        case CallInfo::itable_call:
            cp_cache_entry->set_itable_call(
              bytecode,
              info.resolved_klass(),
              info.resolved_method(),
              info.itable_index());
            break;
    }
}
```

### resolve_invoke

```c++
void LinkResolver::resolve_invoke(CallInfo& result, Handle recv, const constantPoolHandle& pool, int index, Bytecodes::Code byte, TRAPS) {
    switch (byte) {
        case Bytecodes::_invokevirtual:
            // result: CallInfo info
            // recv: Handle receiver
            // pool: constantPoolHandle pool
            // index: 盲猜是常量池的索引
            resolve_invokevirtual(result, recv, pool, index, CHECK);
            break;
    }
}

void LinkResolver::resolve_invokevirtual(CallInfo& result, Handle recv,
                                          const constantPoolHandle& pool, int index,
                                          TRAPS) {
    LinkInfo link_info(pool, index, CHECK);
    Klass* recvrKlass = recv.is_null() ? (Klass*)NULL : recv->klass();
    resolve_virtual_call(result, recv, recvrKlass, link_info, /*check_null_or_abstract*/true, CHECK);
}

void LinkResolver::runtime_resolve_virtual_method(CallInfo& result,
                                                  const methodHandle& resolved_method,
                                                  Klass* resolved_klass,
                                                  Handle recv,
                                                  Klass* recv_klass,
                                                  bool check_null_and_abstract,
                                                  TRAPS) {
    int vtable_index = Method::invalid_vtable_index;
    if (resolved_method->method_holder()->is_interface()) {
        selected_method = methodHandle(THREAD, recv_klass->method_at_vtable(vtable_index));
    } else {
        vtable_index = resolved_method->vtable_index();
        if (vtable_index == Method::nonvirtual_vtable_index) {
            selected_method = resolved_method;
        } else {
            selected_method = methodHandle(THREAD, recv_klass->method_at_vtable(vtable_index));
        }
    }
    result.set_virtual(resolved_klass, recv_klass, resolved_method, selected_method, vtable_index, CHECK);
}
```

## vtable

### 结构体

```c++
class vtableEntry {
    Method* _method;
    void set(Method* method)  {
        _method = method;
    }
};
```

```c++
class klassVtable {
    Klass*       _klass; 
    int          _tableOffset;
};
```

### 初始化

vtable 的初始化

```c++
void klassVtable::put_method_at(Method* m, int index) {
    // 把 m 放到 klass 后面
    table()[index].set(m);
}

void klassVtable::initialize_vtable(bool checkconstraints, TRAPS) {
    // 父类
    Klass* super = _klass->java_super();
    // 父类虚拟表占用的大小
    int super_vtable_len = initialize_from_super(super);
    if (_klass->is_array_klass()) {
    } else {
        // 拿到所有方法
        Array<Method*>* methods = InstanceKlass::cast(_klass)->methods();
        // 方法的个数
        int len = methods->length();
        // 起始索引
        int initialized = super_vtable_len;
        for (int i = 0; i < len; i++) {
            // 方法的句柄
            methodHandle mh(THREAD, methods->at(i));
            // 判断是否存在继承关系，存在的话，需要顶掉父类里被 override 的方法
            bool needs_new_entry = update_inherited_vtable(
                    InstanceKlass::cast(_klass), mh, super_vtable_len, -1, checkconstraints, CHECK);
            
            if (needs_new_entry) {
                put_method_at(mh(), initialized);
                mh()->set_vtable_index(initialized);
                initialized++;
            }
        }
    }
}
```

#### klassVtable.table()

```c++
class klassVtable {
    Klass*       _klass; 
    int          _tableOffset;
    vtableEntry* table() const      {
        // _tableOffset == vtable_start_offset
        // vtable 在 klass 后面
        return (vtableEntry*)(address(_klass) + _tableOffset); 
    }
};
```

#### initialize_vtable

```c++
int klassVtable::initialize_from_super(Klass* super) {
    if (super == NULL) {
        return 0;
    } else if (is_preinitialized_vtable()) {
        return super->vtable().length();
    } else {
        klassVtable superVtable = super->vtable();
        // 把父类所有的虚拟表全部复制到子类的虚拟表中
        superVtable.copy_vtable_to(table());
        // 返回长度
        return superVtable.length();
    }
    
}
```

### 调用链

```c++
bool InstanceKlass::link_class_impl(bool throw_verifyerror, TRAPS) {
    if (!is_linked()) {
        ClassLoaderData * loader_data = class_loader_data();
        if (!(is_shared() &&
                loader_data->is_the_null_class_loader_data())) {
            vtable().initialize_vtable(true, CHECK_false);
        }
    }
}

void InstanceKlass::link_class(TRAPS) {
    if (!is_linked()) {
        link_class_impl(true, CHECK);
    }
}

void InstanceKlass::initialize_impl(TRAPS) {
    link_class(CHECK);
}

void InstanceKlass::initialize(TRAPS) {
    if (this->should_be_initialized()) {
        initialize_impl(CHECK);
    }
}
```

### update_inherited_vtable

判断一个方法是否存在 override 关系

```c++
bool klassVtable::update_inherited_vtable(InstanceKlass* klass, const methodHandle& target_method,
                                          int super_vtable_len, int default_index,
                                          bool checkconstraints, TRAPS) {
    
    target_method()->set_vtable_index(Method::nonvirtual_vtable_index);
    
    // Private, static and <init> methods are never in
    // 私有方法、静态方法 不用添加虚拟表
    // vmSymbols::object_initializer_name(): jdk 内置的一票方法也不需要
    if (target_method()->is_private() || target_method()->is_static() ||
          (target_method()->name()->fast_compare(vmSymbols::object_initializer_name()) == 0)) {
        return false;
    }
    bool allocate_new = true;
    // final 可能不需要（如果没有父类一定不需要）
    if (target_method->is_final_method(klass->access_flags())) {
        allocate_new = false;
    } else if (klass->is_interface()) {
        // 当前是接口类，所有方法都不需要
        allocate_new = false;
        if ((!is_default || !target_method()->has_itable_index())) {
            target_method()->set_vtable_index(Method::pending_itable_index);
        }
    }
    // 没有父类，如果不是 final 方法，还是需要虚拟表的
    Klass* super = klass->super();
    if (super == NULL) {
        return allocate_new;
    }
    // 方法的名称
    Symbol* name = target_method()->name();
    // 方法的签名（参数 + 返回值）
    Symbol* signature = target_method()->signature();
    Klass* target_klass = target_method()->method_holder();
    if (target_klass == NULL) {
        target_klass = _klass;
    }
    Handle target_loader(THREAD, target_klass->class_loader());
  
    for(int i = 0; i < super_vtable_len; i++) {
        Method* super_method;
        // 获取父类中第 i 个满足虚拟表条件的方法
        if (is_preinitialized_vtable()) {
            klassVtable superVtable = super->vtable();
            super_method = superVtable.method_at(i);
        } else {
            super_method = method_at(i);
        }
        
        // 需要满足以下条件：
        // 1. 名称必须相同
        // 2. 签名必须一致
        // 3. 当前的类不能是接口 或者 基类方法是 public 或者 方法属于 Object 类
        if (super_method->name() == name && super_method->signature() == signature &&
                        (!_klass->is_interface() ||
                         !SystemDictionary::is_nonpublic_Object_method(super_method))) {
             InstanceKlass* super_klass =  super_method->method_holder();
             // Whether the method is being overridden
             bool overrides = false;
             
             // 需要满足以下条件
             // 1. 方法不能是私有
             // 2. 需要满足以下条件之一
             //     1. 是一个接口的 default 方法
             //     2. 不是 private，且是同一个类加载器
             //     3. 版本兼容
             if (!super_method->is_private() &&
                  (is_default
                        // 通俗点儿说，方法不能是 private，或者不是同一个类加载器，都不能叫做 override
                      || ((super_klass->is_override(super_method, target_loader, target_classname, THREAD))
                      // 版本在 1.7 及以上，没有的话需要校验又没有 override 注解
                      || ((klass->major_version() >= VTABLE_TRANSITIVE_OVERRIDE_VERSION)
                      && ((super_klass = find_transitive_override(super_klass,
                                         target_method, i, target_loader,
                                         target_classname, THREAD))
                                         != (InstanceKlass*)NULL))))) {
                 if (!target_method()->is_package_private()) {
                     // 包私有
                     allocate_new = false;
                 }
                 // 顶掉 vtable 中同位置父类的方法
                 put_method_at(target_method(), i);
                 if (!is_default) {
                     target_method()->set_vtable_index(i);
                 }
             }
        }
    }
    return allocate_new;
}

static bool is_nonpublic_Object_method(Method* m) {
    // 1. 方法不是 public
    // 2. 方法所属的类是 Object 等类
    return !m->is_public() && m->method_holder() == SystemDictionary::Object_klass();
}
```

```c++
bool InstanceKlass::is_override(const methodHandle& super_method, Handle targetclassloader, Symbol* targetclassname, TRAPS) {
    if (super_method->is_private()) {
        // 基类方法是私有
        return false;
    }
    if ((super_method->is_protected()) ||
            (super_method->is_public())) {
        // 基类方法是 protected 或者 public
        return true;
    }
    // 类加载器相同，或者有继承关系
    // 两个方法所属类的包名一致，说明是个 default 类型方法
    return(is_same_class_package(targetclassloader(), targetclassname)); 
}
```