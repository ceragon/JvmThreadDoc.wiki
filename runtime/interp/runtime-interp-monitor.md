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

## 字节码

### monitorEnter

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
    // 上面的步骤是从 monitor_block 表中找一个空位，找到后会将地址保存到 rmon 中
    // 判断 rmon 是否为0
    __ testptr(rmon, rmon);
    // 不为 0 就表示找到了空位
    __ jcc(Assembler::notZero, allocated);
    
}
```