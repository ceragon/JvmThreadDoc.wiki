# java 线程的创建全流程

## Glibc 创建线程

### pthread_create 声明

> __restrict: 是c99标准引入的，它只可以用于限定和约束指针，并表明指针是访问一个数据对象的唯一且初始的方式.
> 即它告诉编译器，所有修改该指针所指向内存中内容的操作都必须通过该指针来修改,而不能通过其它途径(其它变量或指针)来修改

```c
extern int pthread_create (pthread_t *__restrict __newthread,
			   const pthread_attr_t *__restrict __attr,
			   void *(*__start_routine) (void *),
			   void *__restrict __arg) __THROWNL __nonnull ((1, 3));
```

- **__newthread:** 返回线程的 tid，或者说线程描述符
- **__attr:** 线程的属性
- **\*(\*__start_routine) (void \*):** 线程入口函数的指针
- **__arg:** 参数

## Jvm 创建 linux 线程

```c++
bool os::create_thread(Thread* thread, ThreadType thr_type, size_t req_stack_size) {
    pthread_attr_t attr;
    // attr 初始化
    pthread_attr_init(&attr);
    // attr 修改状态
    pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);
    // 计算线程栈空间大小
    size_t stack_size = os::Posix::get_initial_stack_size(thr_type, req_stack_size);
    size_t guard_size = os::Linux::default_guard_size(thr_type);
    if (stack_size <= SIZE_MAX - guard_size) {
        stack_size += guard_size;
    }
    // 修改线程的栈空间大小
    int status = pthread_attr_setstacksize(&attr, stack_size);
    // 修改线程保护页的大小
    pthread_attr_setguardsize(&attr, os::Linux::default_guard_size(thr_type));
    pthread_t tid;
    // 创建 linux 原生线程
    int ret = pthread_create(&tid, &attr, (void* (*)(void*)) thread_native_entry, thread);
}
```

### 涉及的相关 Glibc 调用

<details>
<summary>内容</summary>

#### pthread_attr 结构体

```c
union pthread_attr_t {
    // __SIZEOF_PTHREAD_ATTR_T = 56
    char __size[__SIZEOF_PTHREAD_ATTR_T];
    long int __align;
};
```

```c
struct pthread_attr {
    /* Scheduler parameters and priority.  */
    struct sched_param schedparam;
    int schedpolicy;
    /* Various flags like detachstate, scope, etc.  */
    int flags;
    /* Size of guard area.  */
    size_t guardsize;
    /* Stack handling.  栈的起始地址*/
    void *stackaddr;
    size_t stacksize;
    /* Affinity map.  */
    cpu_set_t *cpuset;
    size_t cpusetsize;
};
```

#### pthread_attr_init

```c
int __pthread_attr_init_2_1 (pthread_attr_t *attr) {
    struct pthread_attr *iattr;
    // 将 attr 指向的内存都重置为 0， 长度是 __SIZEOF_PTHREAD_ATTR_T 字节
    memset (attr, '\0', __SIZEOF_PTHREAD_ATTR_T);
    iattr = (struct pthread_attr *) attr;
    iattr->guardsize = __getpagesize ();
    return 0;
}
```

#### pthread_attr_setdetachstate

```c
#define ATTR_FLAG_DETACHSTATE		0x0001
int __pthread_attr_setdetachstate (pthread_attr_t *attr, int detachstate) {
    struct pthread_attr *iattr;
    iattr = (struct pthread_attr *) attr;
//  if (detachstate != PTHREAD_CREATE_DETACHED
//      && __builtin_expect (detachstate != PTHREAD_CREATE_JOINABLE, 0))
//    return EINVAL;
    /* Set the flag.  It is nonzero if threads are created detached.  */
    if (detachstate == PTHREAD_CREATE_DETACHED)
        iattr->flags |= ATTR_FLAG_DETACHSTATE;
//    else
//        iattr->flags &= ~ATTR_FLAG_DETACHSTATE;
    return 0;
}
```

#### pthread_attr_setstacksize

```c
int __pthread_attr_setstacksize (pthread_attr_t *attr, size_t stacksize) {
  struct pthread_attr *iattr;
  iattr = (struct pthread_attr *) attr;
//  /* Catch invalid sizes.  */
//  int ret = check_stacksize_attr(stacksize);
//  if (ret)
//    return ret;

  iattr->stacksize = stacksize;
  return 0;
}
```

#### pthread_attr_setguardsize

```c
int pthread_attr_setguardsize (pthread_attr_t *attr, size_t guardsize) {
    attr->__guardsize = guardsize;
    return 0;
}
```

</details>

### thread_native_entry 线程启动后的调用点

```c++
static void *thread_native_entry(Thread *thread) {
    // 省略
    thread->call_run();
    // 省略
}
```

```c++
void Thread::call_run() {
    this->run();
}
```

## Jvm 创建 java 线程

```c++
JavaThread::JavaThread(ThreadFunction entry_point, size_t stack_sz) :Thread() {
//    initialize();
//    _jni_attach_state = _not_attaching_via_jni;
    os::ThreadType thr_type = os::java_thread;
    // 保存线程的调用入口
    set_entry_point(entry_point);
    // 创建 jvm 线程
    os::create_thread(this, thr_type, stack_sz); 
}

// 调用 os::create_thread 之后， jvm 线程的调用入口会调用 Thread 类的 run() 方法
void JavaThread::run() {
    // 初始化 TLab
    this->initialize_tlab();
    // 记录栈空间的基址。linux_x86 什么也不做
    this->record_base_of_stack_pointer();
    // 在栈的底部加一段守护内存页，防止栈指针溢出
    this->create_stack_guard_pages();
    // linux_x86 什么也不做
    this->cache_global_variables();
    // 省略代码
    thread_main_inner();
}

void JavaThread::thread_main_inner() {
    {
        {
          ResourceMark rm(this);
          // 修改原生线程的名称
          this->set_native_thread_name(this->get_thread_name());
        }
        HandleMark hm(this);
        // 执行jvm 的 java 线程的调用入口函数
        this->entry_point()(this, this);
    }
    this->exit(false);
}
```

```c++
JVM_ENTRY(void, JVM_StartThread(JNIEnv* env, jobject jthread))
    JavaThread *native_thread = NULL;
    {
        MutexLocker mu(Threads_lock);
        jlong size = java_lang_Thread::stackSize(JNIHandles::resolve_non_null(jthread));
        size_t sz = size > 0 ? (size_t) size : 0;
        native_thread = new JavaThread(&thread_entry, sz);    
    }    
    Thread::start(native_thread);
JVM_END
```

```c++
static JNINativeMethod methods[] = {
    {"start0",           "()V",        (void *)&JVM_StartThread}, // jni调用的 start0 方法，会间接调用上面的入口点
    {"stop0",            "(" OBJ ")V", (void *)&JVM_StopThread},
    {"isAlive",          "()Z",        (void *)&JVM_IsThreadAlive},
    {"suspend0",         "()V",        (void *)&JVM_SuspendThread},
    {"resume0",          "()V",        (void *)&JVM_ResumeThread},
    {"setPriority0",     "(I)V",       (void *)&JVM_SetThreadPriority},
    {"yield",            "()V",        (void *)&JVM_Yield},
    {"sleep",            "(J)V",       (void *)&JVM_Sleep},
    {"currentThread",    "()" THD,     (void *)&JVM_CurrentThread},
    {"countStackFrames", "()I",        (void *)&JVM_CountStackFrames},
    {"interrupt0",       "()V",        (void *)&JVM_Interrupt},
    {"isInterrupted",    "(Z)Z",       (void *)&JVM_IsInterrupted},
    {"holdsLock",        "(" OBJ ")Z", (void *)&JVM_HoldsLock},
    {"getThreads",        "()[" THD,   (void *)&JVM_GetAllThreads},
    {"dumpThreads",      "([" THD ")[[" STE, (void *)&JVM_DumpThreads},
    {"setNativeName",    "(" STR ")V", (void *)&JVM_SetNativeThreadName},
};
```

## jdk 创建java线程

```java
public class Thread implements Runnable {
    private ThreadGroup group;

    public synchronized void start() {
        group.add(this);
        start0();
    }
}
```