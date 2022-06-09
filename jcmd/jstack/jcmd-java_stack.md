# java 栈结构

## 最后一帧

```c++
javaVFrame* JavaThread::last_java_vframe(RegisterMap *reg_map) {
    // 栈顶
    frame f = last_frame();
    // 下面的作用是从栈顶开始，找到一个java的栈帧，并转换为 javaVFrame
    for (vframe* vf = vframe::new_vframe(&f, reg_map, this); vf; vf = vf->sender()) {
        if (vf->is_java_frame()) return javaVFrame::cast(vf);
    }
    return NULL;
}
```

```c++
class JavaThread: public Thread {
    JavaFrameAnchor _anchor;
    // 获取最后一帧
    frame last_frame() {
        _anchor.make_walkable(this);
        return pd_last_frame();
    }
};
```

### make_walkable

```c++
void JavaFrameAnchor::make_walkable(JavaThread* thread) {
    if (walkable()) return;
    capture_last_Java_pc();
}

void JavaFrameAnchor::capture_last_Java_pc() {
    // _last_Java_sp 表示线程最后一次的栈指针值
    // _last_Java_sp[-1] 表示取出 _last_Java_sp - 1 之后的指针指向的值
    // 该值正好是调用 call_vm_helper 之前的返回地址
    _last_Java_pc = (address)_last_Java_sp[-1];
}
```

```c++
class JavaFrameAnchor {
    intptr_t* volatile _last_Java_sp;
    volatile  address _last_Java_pc;
    // x86 架构相关 
    // FP value associated with _last_Java_sp:
    // fp 是栈帧的基址，也就是 rbp
    intptr_t* volatile        _last_Java_fp;
    bool walkable(void) {
        return _last_Java_sp != NULL && _last_Java_pc != NULL; 
    }
};
```

### pd_last_frame

```c++
frame JavaThread::pd_last_frame() {
    // sp: 线程栈顶指针
    // fp: 栈帧基址指针
    // pc: 调用 call_vm_helper 的返回地址
    return frame(_anchor.last_Java_sp(), _anchor.last_Java_fp(), _anchor.last_Java_pc());
}
```

```c++
class frame {
    intptr_t* _sp; // stack pointer (from Thread::last_Java_sp)
    address   _pc; // program counter (the next instruction after the call)
    CodeBlob* _cb; // CodeBlob that "owns" pc
    enum deopt_state {
        not_deoptimized,
        is_deoptimized,
        unknown
    };
    deopt_state _deopt_state;
};

inline frame::frame(intptr_t* sp, intptr_t* fp, address pc) {
    init(sp, fp, pc);
}

inline void frame::init(intptr_t* sp, intptr_t* fp, address pc) {
    _sp = sp;
    _unextended_sp = sp;
    _fp = fp;
    _pc = pc;
    // 调用 call_vm_helper 的地址，是字节码代码的一部分，这里就相当于拿到字节码代码块的首地址
    _cb = CodeCache::find_blob(pc);
    address original_pc = CompiledMethod::get_deopt_original_pc(this);
    if (original_pc != NULL) {
        // 说明这一帧对应的方法已经被 jit 优化过了
        _pc = original_pc;
        _deopt_state = is_deoptimized;
    } else {
        // 还处于解释执行阶段
        _deopt_state = not_deoptimized;
    }
}
```

## 遍历上一帧

```c++
class vframe: public ResourceObj {
    frame        _fr;
};
vframe* vframe::sender() const {
    RegisterMap temp_map = *register_map();
    // is_first_frame 靠的是当前帧的 last_java_sp 是不是空，因为起始帧的该值为 0
    if (_fr.is_entry_frame() && _fr.is_first_frame()) return NULL;
    frame s = _fr.real_sender(&temp_map);
    if (s.is_first_frame()) return NULL;
    return vframe::new_vframe(&s, &temp_map, thread());
}
```

```c++
frame frame::real_sender(RegisterMap* map) const {
    frame result = sender(map);
    while (result.is_runtime_frame() || result.is_ignored_frame()) {
        // 满足条件继续找上一帧
        result = result.sender(map);
    }
    return result;
}

frame frame::sender(RegisterMap* map) const {
    if (is_entry_frame())       return sender_for_entry_frame(map);
    // 如果是解释执行的帧
    if (is_interpreted_frame()) return sender_for_interpreter_frame(map);
    if (_cb != NULL) {
        return sender_for_compiled_frame(map);
    }
    return frame(sender_sp(), link(), sender_pc());
}
```

```c++
frame frame::sender_for_interpreter_frame(RegisterMap* map) const {
    // 只有非解释执行的帧用这个值
    intptr_t* sender_sp = this->sender_sp();
    // 解释执行的帧，获取 last_sender_sp，也就是调用者的sp
    intptr_t* unextended_sp = interpreter_frame_sender_sp();
    // link() 当前帧的 rbp， sender_pc() 本帧执行结束后的返回值
    return frame(sender_sp, unextended_sp, link(), sender_pc());
}

enum {
    link_offset                                      =  0,
    return_addr_offset                               =  1,
    interpreter_frame_sender_sp_offset               = -1,
};

intptr_t* frame::interpreter_frame_sender_sp() const {
    return (intptr_t*) at(interpreter_frame_sender_sp_offset);
}

inline intptr_t* frame::link() const              {
    return (intptr_t*) *(intptr_t **)addr_at(link_offset); 
}

inline address  frame::sender_pc()           const {
    return *sender_pc_addr(); 
}

inline address* frame::sender_pc_addr()      const { 
    return (address*) addr_at( return_addr_offset); 
}

class frame {
    // fp() 是栈帧的基址
    intptr_t* addr_at(int index) const             { return &fp()[index];    }
};


```

## 栈帧的分类

```c++
vframe* vframe::new_vframe(const frame* f, const RegisterMap* reg_map, JavaThread* thread) {
    // 只要 pc 的值在解释执行的管理范围内，就是解释执行的帧
    if (f->is_interpreted_frame()) {
        // java 解释执行的栈帧
        return new interpretedVFrame(f, reg_map, thread);
    }
    CodeBlob* cb = f->cb();
    if (cb != NULL) {
        // 代码块不为空
        if (cb->is_compiled()) {
            // 只要是被编译后的方法，或者执行过 AOT 的方法，都被视为编译后的代码
            CompiledMethod* nm = (CompiledMethod*)cb;
            // java 编译后的栈帧
            return new compiledVFrame(f, reg_map, thread, nm);
        }
        if (f->is_runtime_frame()) {
            RegisterMap temp_map = *reg_map;
            frame s = f->sender(&temp_map);
            // 非java栈帧
            return new_vframe(&s, &temp_map, thread);
        }
    }
    // 非 java栈帧
    return new externalVFrame(f, reg_map, thread);
}

bool frame::is_interpreted_frame() const  {
    // 由于 pc 指向的是当前栈帧执行的下一条指令地址，
    // 只要指令的地址范围在解释器产生的代码范围内，就说明是解释执行产生的栈帧
    return Interpreter::contains(pc());
}
```

### method

```c++
Method* interpretedVFrame::method() const {
    return fr().interpreter_frame_method();
}

Method* frame::interpreter_frame_method() const {
    Method* m = *interpreter_frame_method_addr();
    return m;
}

enum {
    pc_return_offset                                 =  0,
    interpreter_frame_sender_sp_offset               = -1,
    interpreter_frame_last_sp_offset                 = interpreter_frame_sender_sp_offset - 1,
    interpreter_frame_method_offset                  = interpreter_frame_last_sp_offset - 1,
};

inline Method** frame::interpreter_frame_method_addr() const {
    // 方法指针在栈帧中的位置
    return (Method**)addr_at(interpreter_frame_method_offset);
}

class frame {
    intptr_t*   _fp; // 栈帧的基址
    
    intptr_t* addr_at(int index) const             { return &fp()[index];    }
    intptr_t*   fp() const { return _fp; }
};
```

### bci

```c++
int interpretedVFrame::bci() const {
    // bcp() 返回了字节码的首地址
    // 返回字节码的偏移量
    return method()->bci_from(bcp());
}

int Method::bci_from(address bcp) const {
    // bcp 是字节码的首地址，而 code_base 是方法的第一个字节码的地址
    // 得到偏移量
    return bcp - code_base();
}
```

```c++
u_char* interpretedVFrame::bcp() const {
    return fr().interpreter_frame_bcp();
}

address frame::interpreter_frame_bcp() const {
    // 字节码的首地址
    address bcp = (address)*interpreter_frame_bcp_addr();
    // 非 native 返回的还是 bcp
    return interpreter_frame_method()->bcp_from(bcp);
}

inline intptr_t* frame::interpreter_frame_bcp_addr() const {
    // 当前栈帧对应的方法的正在执行字节码的首地址
    return (intptr_t*)addr_at(interpreter_frame_bcp_offset);
}
```