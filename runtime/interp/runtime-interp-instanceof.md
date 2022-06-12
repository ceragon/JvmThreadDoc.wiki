# 解释执行 instanceof

## 代码

```c++
void TemplateTable::instanceof() {
    Label done, is_null, ok_is_subtype, quicked, resolved;
    // 测试 rax 的值是否是0
    // 因为 rax 是操作数栈的栈顶，同时也是 instanceof 左边的值
    __ testptr(rax, rax);
    // 为0，说明是空
    __ jcc(Assembler::zero, is_null);
    // rcx 是常量池的首地址
    // rdx instanceof 左边参数在常量池中的地址
    __ get_cpool_and_tags(rcx, rdx);
    // instanceof    #4                  // class java/lang/Object
    // rbx： instanceof 右边参数在常量池中的地址
    __ get_unsigned_2_byte_index_at_bcp(rbx, 1);
    
    // 快速比较一下在常量池中的地址
    __ cmpb(Address(rdx, rbx,
                  Address::times_1,
                  Array<u1>::base_offset_in_bytes()),
          JVM_CONSTANT_Class);
    // 相等，说明一样
    __ jcc(Assembler::equal, quicked);
    __ push(atos);
    call_VM(noreg, CAST_FROM_FN_PTR(address, InterpreterRuntime::quicken_io_cc));
    __ get_vm_result_2(rax, r15_thread);
    __ pop_ptr(rdx);
    __ load_klass(rdx, rdx);
    __ jmpb(resolved);
    
    // ======== quicked
    __ bind(quicked);
    // 加载 instanceof 左对象的 klass 信息
    __ load_klass(rdx, rax);
    // 加载解析后的 class
    __ load_resolved_klass_at_index(rcx, rbx, rax);
    
    // ========
    __ bind(resolved);
    
    __ gen_subtype_check(rdx, ok_is_subtype);
    __ xorl(rax, rax);
    __ jmpb(done);
    __ bind(ok_is_subtype);
    __ movl(rax, 1);
    
    // =========== is_null ============
    if (ProfileInterpreter) {
        __ jmp(done);
        __ bind(is_null);
        __ profile_null_seen(rcx);
    } else {
        __ bind(is_null);
    }
    __ bind(done);
}
```