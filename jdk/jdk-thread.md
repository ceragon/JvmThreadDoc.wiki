# Thread

## isInterrupted

```c++
JVM_QUICK_ENTRY(jboolean, JVM_IsInterrupted(JNIEnv* env, jobject jthread, jboolean clear_interrupted))
  JVMWrapper("JVM_IsInterrupted");

  ThreadsListHandle tlh(thread);
  JavaThread* receiver = NULL;
  // 將 jthread 转化为 jvm 的 JavaThread。并返回线程是否活跃
  bool is_alive = tlh.cv_internal_thread_to_JavaThread(jthread, &receiver, NULL);
  if (is_alive) {
    // jthread refers to a live JavaThread.
    return (jboolean) Thread::is_interrupted(receiver, clear_interrupted != 0);
  } else {
      // 不活跃也认为没有被打断
    return JNI_FALSE;
  }
JVM_END
```

```c++
bool Thread::is_interrupted(Thread* thread, bool clear_interrupted) {
    return os::is_interrupted(thread, clear_interrupted);
}
```

```c++
bool os::is_interrupted(Thread* thread, bool clear_interrupted) {
    OSThread* osthread = thread->osthread();
    bool interrupted = osthread->interrupted();
    if (interrupted && clear_interrupted) {
        osthread->set_interrupted(false);
    }
    return interrupted;
}
```