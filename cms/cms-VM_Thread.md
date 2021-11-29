# VM Thread
## 创建过程
```c++
// vmThread.cpp
VMThread::VMThread() : NamedThread() {
    set_name("VM Thread");
}
void VMThread::create() {
    _vm_thread = new VMThread();
}

jint Threads::create_vm(JavaVMInitArgs* args, bool* canTryAgain) {
    VMThread::create();
    Thread* vmthread = VMThread::vm_thread();
    os::create_thread(vmthread, os::vm_thread);
    os::start_thread(vmthread);
}
```
## run 方法
```c++
void VMThread::run() {
    this->initialize_named_thread();
    this->loop();
}
void VMThread::loop() {    
    while(true) {
        // 代码省略
    }
}
```

## 任务列表
### loop
位置：VMThread::loop
