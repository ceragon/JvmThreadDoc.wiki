# jstack

## 显示样例

```bash
$ jstack -l 407413
2022-05-29 17:02:15
Full thread dump OpenJDK 64-Bit Server VM (11.0.14.1+1-b2043.45 mixed mode):

Threads class SMR info:
_java_thread_list=0x00007f15902cd2b0, length=65, elements={
0x00007f16641ea800, 0x00007f16641ef000, 0x00007f1664204000, 0x00007f1664206000,
0x00007f1664208000, 0x00007f166420a000, 0x00007f166420c000, 0x00007f166428e800,
...
}

"Thread-0" #13 daemon prio=5 os_prio=0 cpu=396589.75ms elapsed=17301.03s tid=0x00007f1664714800 nid=0x63789 waiting on condition  [0x00007f15c53fe000]
   java.lang.Thread.State: TIMED_WAITING (sleeping)
        at java.lang.Thread.sleep(java.base@11.0.14.1/Native Method)
        at org.jetbrains.projector.server.ProjectorServer$createUpdateThread$1.invoke(ProjectorServer.kt:253)
        at org.jetbrains.projector.server.ProjectorServer$createUpdateThread$1.invoke(ProjectorServer.kt:231)
        at kotlin.concurrent.ThreadsKt$thread$thread$1.run(Thread.kt:30)
   Locked ownable synchronizers:
        - None

...        

"VM Thread" os_prio=0 cpu=13675.75ms elapsed=17301.90s tid=0x00007f16641e2000 nid=0x6377c runnable
...

JNI global refs: 132, weak refs: 643
```

## 显示源码

```java
public class JStack {
    public static void main(String[] args) throws Exception {
        boolean locks = false;
        boolean extended = false;
        int optionCount = 0;
        while (optionCount < args.length) {
            String arg = args[optionCount];
            if (arg.equals("-l")) {
                // 打印锁信息
                locks = true;
            } else {
                if (arg.equals("-e")) {
                    // 打印线程占用的 cpu 时间
                    extended = true;
                }
            }
            optionCount++;
        }
        // 最后一个参数是 pid
        String pidArg = args[optionCount];
        String params[] = new String[]{""};
        if (extended) {
            params[0] += "-e ";
        }
        if (locks) {
            params[0] += "-l";
        }

        ProcessArgumentMatcher ap = new ProcessArgumentMatcher(pidArg);
        Collection<String> pids = ap.getVirtualMachinePids(JStack.class);
        for (String pid : pids) {
            runThreadDump(pid, params);
        }
    }

    // Attach to pid and perform a thread dump
    private static void runThreadDump(String pid, String args[]) throws Exception {
        VirtualMachine vm = null;
        vm = VirtualMachine.attach(pid);
        InputStream in = ((HotSpotVirtualMachine) vm).remoteDataDump((Object[]) args);
        byte b[] = new byte[256];
        int n;
        do {
            n = in.read(b);
            if (n > 0) {
                String s = new String(b, 0, n, "UTF-8");
                System.out.print(s);
            }
        } while (n > 0);
    }
}
```

### jdk 执行 attach

```java
public abstract class VirtualMachine {
    public static VirtualMachine attach(String id) throws AttachNotSupportedException, IOException {
        List<AttachProvider> providers = AttachProvider.providers();
        for (AttachProvider provider : providers) {
            return provider.attachVirtualMachine(id);
        }
    }
}
```

```java
public class AttachProviderImpl extends HotSpotAttachProvider {
    public VirtualMachine attachVirtualMachine(String vmid)
            throws AttachNotSupportedException, IOException {
        return new VirtualMachineImpl(this, vmid);
    }
}
```

```java
public class VirtualMachineImpl extends HotSpotVirtualMachine {
    private static final String tmpdir = "/tmp";
    String socket_path;

    VirtualMachineImpl(AttachProvider provider, String vmid)
            throws AttachNotSupportedException, IOException {
        int pid;
        pid = Integer.parseInt(vmid);
        int ns_pid = getNamespacePid(pid);
        File socket_file = findSocketFile(pid, ns_pid);
        // 例如：socket_path=/proc/407413/root/tmp/.java_pid407413
        socket_path = socket_file.getPath();
        int s = socket();
        connect(s, socket_path);
    }

    private File findSocketFile(int pid, int ns_pid) {
        String root = "/proc/" + pid + "/root/" + tmpdir;
        return new File(root, ".java_pid" + ns_pid);
    }
    static native int socket() throws IOException;
    static native void connect(int fd, String path) throws IOException;
}
```

### jdk 执行 thread dump

```java
public abstract class HotSpotVirtualMachine extends VirtualMachine {
    public InputStream remoteDataDump(Object... args) throws IOException {
        return executeCommand("threaddump", args);
    }

    public InputStream executeCommand(String cmd, Object... args) throws IOException {
        return execute(cmd, args);
    }
}
```

```java
InputStream execute(String cmd, Object ... args) throws AgentLoadException, IOException {
    private final static String PROTOCOL_VERSION = "1";
    InputStream execute(String cmd, Object ... args) throws AgentLoadException, IOException {
        // create UNIX socket
        int s = socket();
        connect(s, socket_path);
        IOException ioe = null;
        writeString(s, PROTOCOL_VERSION);
        for (int i=0; i<3; i++) {
            if (i < args.length && args[i] != null) {
                writeString(s, (String)args[i]);
            } else {
                writeString(s, "");
            }
        }
        SocketInputStream sis = new SocketInputStream(s);
        int completionStatus;
        completionStatus = readInt(sis);
        if (completionStatus != 0) {
        }
        return sis;
    }
    private void writeString(int fd, String s) throws IOException {
        byte b[];
        b = s.getBytes("UTF-8");
        VirtualMachineImpl.write(fd, b, 0, b.length);
        byte b[] = new byte[1];
        b[0] = 0;
        write(fd, b, 0, 1);
    }
    
    static native int read(int fd, byte buf[], int off, int bufLen) throws IOException;

    static native void write(int fd, byte buf[], int off, int bufLen) throws IOException;
}
```

## jvm 执行 socket

```c
enum __socket_type
{
    SOCK_STREAM = 1,		/* Sequenced, reliable, connection-based
				   byte streams.  */
    #define SOCK_STREAM SOCK_STREAM
};
```

```c++
#define PF_LOCAL	1	/* Local to host (pipes and file-domain).  */
#define PF_UNIX		PF_LOCAL /* POSIX name for PF_LOCAL.  */
JNIEXPORT jint JNICALL Java_sun_tools_attach_VirtualMachineImpl_socket
  (JNIEnv *env, jclass cls)
{
    // 建立一个本地的，tcp 协议的 socket
    int fd = socket(PF_UNIX, SOCK_STREAM, 0);
    if (fd == -1) {
        JNU_ThrowIOExceptionWithLastError(env, "socket");
    }
    return (jint)fd;
}

```

## jvm 执行 connect

```c++
JNIEXPORT void JNICALL Java_sun_tools_attach_VirtualMachineImpl_connect
  (JNIEnv *env, jclass cls, jint fd, jstring path)
{
    jboolean isCopy;
    // 将 path 转换为 utf-8 的字符串
    const char* p = GetStringPlatformChars(env, path, &isCopy);
    struct sockaddr_un addr;
    addr.sun_family = AF_UNIX;
    strncpy(addr.sun_path, p, sizeof(addr.sun_path) - 1);
    // 通过 fd 与 addr 产生 tcp 通信
    connect(fd, (struct sockaddr*)&addr, sizeof(addr));
}
```

## jvm 执行 read 和 write

### write

```c++
JNIEXPORT void JNICALL Java_sun_tools_attach_VirtualMachineImpl_write
  (JNIEnv *env, jclass cls, jint fd, jbyteArray ba, jint off, jint bufLen)
{
    unsigned char buf[128];
    size_t len = sizeof(buf);
    (*env)->GetByteArrayRegion(env, ba, off, len, (jbyte *)buf);
    RESTARTABLE(write(fd, buf, len), n);
}
```

### read

```c++
JNIEXPORT jint JNICALL Java_sun_tools_attach_VirtualMachineImpl_read
  (JNIEnv *env, jclass cls, jint fd, jbyteArray ba, jint off, jint baLen)
{
    unsigned char buf[128];
    size_t len = sizeof(buf);
    size_t n;
    RESTARTABLE(read(fd, buf, len), n);
    return n;
}
```

## jvm 执行命令的 listener

### init

表明了所有的命令会在 Attach Listener 线程中执行

```c++
void AttachListener::init() {
    const char thread_name[] = "Attach Listener";
    Handle string = java_lang_String::create_from_str(thread_name, THREAD);
    Handle thread_group (THREAD, Universe::system_thread_group());
    Handle thread_oop = JavaCalls::construct_new_instance(SystemDictionary::Thread_klass(),
                       vmSymbols::threadgroup_string_void_signature(),
                       thread_group,
                       string,
                       THREAD);
    JavaThread* listener_thread = new JavaThread(&attach_listener_thread_entry);
    java_lang_Thread::set_thread(thread_oop(), listener_thread);
    Thread::start(listener_thread);
}
```

```c++
int LinuxAttachListener::init() {
    char path[UNIX_PATH_MAX]; 
    char initial_path[UNIX_PATH_MAX]; 
    int listener;                      // listener socket (file descriptor)
    // 举例 path == /proc/407413/root/tmp/.java_pid407413
    int n = snprintf(path, UNIX_PATH_MAX, "%s/.java_pid%d",
                   os::get_temp_directory(), os::current_process_id());
    n = snprintf(initial_path, UNIX_PATH_MAX, "%s.tmp", path);
    // 监听套接字
    listener = ::socket(PF_UNIX, SOCK_STREAM, 0);
    struct sockaddr_un addr;
    addr.sun_family = AF_UNIX;
    strcpy(addr.sun_path, initial_path);
    // 绑定
    int res = ::bind(listener, (struct sockaddr*)&addr, sizeof(addr));
    // 开启监听
    res = ::listen(listener, 5);
    // 由于是文件监听，改变权限和所属
    RESTARTABLE(::chmod(initial_path, S_IREAD|S_IWRITE), res);
    RESTARTABLE(::chown(initial_path, geteuid(), getegid()), res);
    res = ::rename(initial_path, path);
    set_path(path);
    set_listener(listener);
    return 0;
}
```

### 读取请求

```c++
static AttachOperationFunctionInfo funcs[] = {
  { "agentProperties",  get_agent_properties },
  { "datadump",         data_dump },
  { "dumpheap",         dump_heap },
  { "load",             load_agent },
  { "properties",       get_system_properties },
  { "threaddump",       thread_dump },
  { "inspectheap",      heap_inspection },
  { "setflag",          set_flag },
  { "printflag",        print_flag },
  { "jcmd",             jcmd },
  { NULL,               NULL }
};
static void attach_listener_thread_entry(JavaThread* thread, TRAPS) {
    for (;;) {
        AttachOperation* op = AttachListener::dequeue();
        AttachOperationFunctionInfo* info = NULL;
        // 找到一个匹配名字的 func
        for (int i=0; funcs[i].name != NULL; i++) {
            const char* name = funcs[i].name;
            if (strcmp(op->name(), name) == 0) {
                info = &(funcs[i]);
                break;
            }
        }
        // 执行这个 func
        res = (info->func)(op, &st);
        // 通知请求执行完成
        op->complete(res, &st);
    }
}
```

```c++
AttachOperation* AttachListener::dequeue() {
    AttachOperation* op = LinuxAttachListener::dequeue();
    return op;
}
```

```c++
LinuxAttachOperation* LinuxAttachListener::dequeue() {
    for (;;) {
        int s;
        struct sockaddr addr;
        socklen_t len = sizeof(addr);
        RESTARTABLE(::accept(listener(), &addr, &len), s);
        LinuxAttachOperation* op = read_request(s);
        return op;
    }
}
```

```c++
LinuxAttachOperation* LinuxAttachListener::read_request(int s) {
    char ver_str[8];
    const int max_len = (sizeof(ver_str) + 1) + (AttachOperation::name_length_max + 1) +
            AttachOperation::arg_count_max*(AttachOperation::arg_length_max + 1);
    sprintf(ver_str, "%d", ATTACH_PROTOCOL_VER);
    char buf[max_len];
    int off = 0;
    int left = max_len;
    int n;
    // 从 socket 中读取数据
    RESTARTABLE(read(s, buf+off, left), n);
    
    ArgumentIterator args(buf, (max_len)-left);
    // 协议版本
    char* v = args.next();
    // 协议名称
    char* name = args.next();
    LinuxAttachOperation* op = new LinuxAttachOperation(name);
    for (int i=0; i<AttachOperation::arg_count_max; i++) {
        char* arg = args.next();
        // 为参数赋值
        op->set_arg(i, arg);
    }
    op->set_socket(s);
    return op;
}
```

## jvm 执行 threaddump 命令

```c++
static jint thread_dump(AttachOperation* op, outputStream* out) {
    bool print_concurrent_locks = false;
    bool print_extended_info = false;
    if (op->arg(0) != NULL) {
        for (int i = 0; op->arg(0)[i] != 0; ++i) {
            if (op->arg(0)[i] == 'l') {
                print_concurrent_locks = true;
            }
            if (op->arg(0)[i] == 'e') {
                print_extended_info = true;
            }
        }
    }
    // thread stacks
    VM_PrintThreads op1(out, print_concurrent_locks, print_extended_info);
    VMThread::execute(&op1);

    // JNI global handles
    VM_PrintJNI op2(out);
    VMThread::execute(&op2);

    // Deadlock detection
    VM_FindDeadlocks op3(out);
    VMThread::execute(&op3);

    return JNI_OK;
}
```

### print threads

```c++
void VM_PrintThreads::doit() {
    Threads::print_on(_out, true, false, _print_concurrent_locks, _print_extended_info);
}
```

```c++
void Threads::print_on(outputStream* st, bool print_stacks,
                       bool internal_format, bool print_concurrent_locks,
                       bool print_extended_info) {
    char buf[32];
    // 对应： 2022-05-29 17:02:15
    st->print_raw_cr(os::local_time_string(buf, sizeof(buf)));
    // 对应： Full thread dump OpenJDK 64-Bit Server VM (11.0.14.1+1-b2043.45 mixed mode):
    st->print_cr("Full thread dump %s (%s %s):",
               Abstract_VM_Version::vm_name(),
               Abstract_VM_Version::vm_release(),
               Abstract_VM_Version::vm_info_string());
    // 换行
    st->cr();
    // Dump concurrent locks
    ConcurrentLocksDump concurrent_locks;
    if (print_concurrent_locks) {
        concurrent_locks.dump_at_safepoint();
    }
    // 对应: Threads class SMR info:
    ThreadsSMRSupport::print_info_on(st);
    st->cr();
    
    ALL_JAVA_THREADS(p) {
        // 例如："Thread-0" #13 daemon prio=5 os_prio=0 cpu=396589.75ms elapsed=17301.03s tid=0x00007f1664714800 nid=0x63789 waiting on condition  [0x00007f15c53fe000]
        //          java.lang.Thread.State: TIMED_WAITING (sleeping)
        p->print_on(st, print_extended_info);
        // 例如： at java.lang.Thread.sleep(java.base@11.0.14.1/Native Method)
        p->print_stack_on(st);
        st->cr();
        if (print_concurrent_locks) {
            concurrent_locks.print_locks_on(p, st);
        }
    }
    // 打印 vm thread 的状态
    VMThread::vm_thread()->print_on(st);
    st->cr();
    // 答应 gc 线程的状态
    Universe::heap()->print_gc_threads_on(st);
    // 打印观察线程的状态
    WatcherThread* wt = WatcherThread::watcher_thread();
    wt->print_on(st);
    st->cr();
    st->flush();
}
```

#### Print Threads class SMR info

```c++
void ThreadsSMRSupport::print_info_on(outputStream* st) {
    st->print_cr("Threads class SMR info:");
    st->print_cr("_java_thread_list=" INTPTR_FORMAT ", length=%u, "
               "elements={", p2i(_java_thread_list),
               _java_thread_list->length());
    // 打印每个线程栈的起始地址
    print_info_elements_on(st, _java_thread_list);
    st->print_cr("}");
}
```

#### 打印单个线程信息

```c++
void JavaThread::print_on(outputStream *st, bool print_extended_info) const {
    st->print_raw("\"");
    // 线程名称
    st->print_raw(get_thread_name());
    st->print_raw("\" ");
    oop thread_oop = threadObj();
    st->print("#" INT64_FORMAT " ", (int64_t)java_lang_Thread::thread_id(thread_oop));
    // 是否是守护线程
    if (java_lang_Thread::is_daemon(thread_oop))  st->print("daemon ");
    // 线程的优先级
    st->print("prio=%d ", java_lang_Thread::priority(thread_oop));
    // 打印额外信息
    Thread::print_on(st, print_extended_info);
    // 线程的 sp 指针地址
    st->print_cr("[" INTPTR_FORMAT "]", (intptr_t)last_Java_sp() & ~right_n_bits(12));
    // java 的线程状态
    st->print_cr("   java.lang.Thread.State: %s", java_lang_Thread::thread_status_name(thread_oop));
    if (is_Compiler_thread()) {
        CompileTask *task = ((CompilerThread*)this)->task();
        if (task != NULL) {
            st->print("   Compiling: ");
            task->print(st, NULL, true, false);
        } else {
            st->print("   No compile task");
        }
        st->cr();
    }
}
```

```c++
void Thread::print_on(outputStream* st, bool print_extended_info) const {
    if (osthread() != NULL) {
        int os_prio;
        if (os::get_native_priority(this, &os_prio) == OS_OK) {
            st->print("os_prio=%d ", os_prio);
        }
        st->print("cpu=%.2fms ", os::thread_cpu_time(const_cast<Thread*>(this), true) / 1000000.0);
        st->print("elapsed=%.2fs ", _statistical_info.getElapsedTime() / 1000.0);
        if (is_Java_thread() && (PrintExtendedThreadInfo || print_extended_info)) {
            size_t allocated_bytes = (size_t) const_cast<Thread*>(this)->cooked_allocated_bytes();
            st->print("allocated=" SIZE_FORMAT "%s ",
                byte_size_in_proper_unit(allocated_bytes),
                proper_unit_for_byte_size(allocated_bytes)
                );
            st->print("defined_classes=" INT64_FORMAT " ", _statistical_info.getDefineClassCount());
        }
        st->print("tid=" INTPTR_FORMAT " ", p2i(this));
        osthread()->print_on(st);
    }
    ThreadsSMRSupport::print_info_on(this, st);
    st->print(" ");
}
```

#### 打印线程的栈信息

```c++
void JavaThread::print_stack_on(outputStream* st) {
    // 线程当前帧对象，或者或栈顶
    vframe* start_vf = last_java_vframe(&reg_map);
    int count = 0;
    // 从栈顶开始遍历， f->sender() 用于查找上一帧
    for (vframe* f = start_vf; f != NULL; f = f->sender()) {
        if (f->is_java_frame()) {
            // vframe 转换 为 javaVFrame
            javaVFrame* jvf = javaVFrame::cast(f);
            // 打印当前帧信息
            java_lang_Throwable::print_stack_element(st, jvf->method(), jvf->bci());
            if (JavaMonitorsInStackTrace) {
                // 如果还需要打印管程的信息，打印当前栈帧持有的锁信息
                jvf->print_lock_info_on(st, count);
            }
        }
        // 记录栈帧深度
        count++;
        if (MaxJavaStackTraceDepth > 0 && MaxJavaStackTraceDepth == count) return;
    }
}

```

```c++
void java_lang_Throwable::print_stack_element(outputStream *st, const methodHandle& method, int bci) {
    Handle mirror (Thread::current(),  method->method_holder()->java_mirror());
    int method_id = method->orig_method_idnum();
    int version = method->constants()->version();
    print_stack_element_to_stream(st, mirror, method_id, version, bci, method->name());
}

static void print_stack_element_to_stream(outputStream* st, Handle mirror, int method_id,
                                          int version, int bci, Symbol* name) {
    char* buf = NEW_RESOURCE_ARRAY(char, buf_len + 64);
    // 格式如：at kotlin.concurrent.ThreadsKt$thread$thread$1.run(
    // 其中 kotlin.concurrent.ThreadsKt$thread$thread$1 为类名，
    // run 为 method_name
    sprintf(buf, "\tat %s.%s(", klass_name, method_name);
    if (module_name != NULL) {
        // 格式如：at java.lang.Thread.sleep(java.base@11.0.14.1/
        if (module_version != NULL) {
            sprintf(buf + (int)strlen(buf), "%s@%s/", module_name, module_version);
        } else {
            sprintf(buf + (int)strlen(buf), "%s/", module_name);
        }
    }
    if (!version_matches(method, version)) {
        strcat(buf, "Redefined)");
    } else {
        int line_number = Backtrace::get_line_number(method, bci);
        if (line_number == -2) {
            strcat(buf, "Native Method)");
        } else {
            if (source_file_name != NULL && (line_number != -1)) {
                sprintf(buf + (int)strlen(buf), "%s:%d)", source_file_name, line_number);
            } else if (source_file_name != NULL) {
                sprintf(buf + (int)strlen(buf), "%s)", source_file_name);
            } else {
                sprintf(buf + (int)strlen(buf), "Unknown Source)");
            }
            CompiledMethod* nm = method->code();
            // 开发模式专用
            if (WizardMode && nm != NULL) {
                sprintf(buf + (int)strlen(buf), "(nmethod " INTPTR_FORMAT ")", (intptr_t)nm);
            }
        }
    }
    st->print_cr("%s", buf);
}
```

## java 的栈结构

### 最后一帧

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

#### make_walkable

```c++
void JavaFrameAnchor::make_walkable(JavaThread* thread) {
    if (walkable()) return;
    capture_last_Java_pc();
}

void JavaFrameAnchor::capture_last_Java_pc() {
    _last_Java_pc = (address)_last_Java_sp[-1];
}
```

```c++
class JavaFrameAnchor {
    intptr_t* volatile _last_Java_sp;
    volatile  address _last_Java_pc;
    // x86 架构相关 
    // FP value associated with _last_Java_sp:
    intptr_t* volatile        _last_Java_fp;
    bool walkable(void) {
        return _last_Java_sp != NULL && _last_Java_pc != NULL; 
    }
};
```

#### pd_last_frame

```c++
frame JavaThread::pd_last_frame() {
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

### 遍历上一帧

```c++
class vframe: public ResourceObj {
    frame        _fr;
};
vframe* vframe::sender() const {
    RegisterMap temp_map = *register_map();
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
        result = result.sender(map);
    }
    return result;
}

frame frame::sender(RegisterMap* map) const {
    if (is_entry_frame())       return sender_for_entry_frame(map);
    if (is_interpreted_frame()) return sender_for_interpreter_frame(map);
    if (_cb != NULL) {
        return sender_for_compiled_frame(map);
    }
    return frame(sender_sp(), link(), sender_pc());
}
```

### 栈帧的分类

```c++
vframe* vframe::new_vframe(const frame* f, const RegisterMap* reg_map, JavaThread* thread) {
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

#### method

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
    return (Method**)addr_at(interpreter_frame_method_offset);
}

class frame {
    intptr_t*   _fp; // frame pointer
    
    intptr_t* addr_at(int index) const             { return &fp()[index];    }
    intptr_t*   fp() const { return _fp; }
};
```




