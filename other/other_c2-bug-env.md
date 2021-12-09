# 关于 env

通过调用栈的分析，可以得出使用那种方式构造的 env

## 定位

1. 调用栈的其中一个信息是 CompileBroker::compiler_thread_loop()

```c++
void CompileBroker::compiler_thread_loop() {
    if (!ciObjectFactory::is_initialized()) {
       ciObjectFactory::initialize();
    }
}
```

2. 再继续查看 initialize 的调用

```c++
void ciObjectFactory::initialize() {
    Arena* arena = new (mtCompiler) Arena(mtCompiler);
    ciEnv initial(arena);
    ciEnv* env = ciEnv::current();
}
```

3. 再看一下 initial 这一行代码，这种写法的意思在调用 ciEnv 的一个单参构造函数

```c++
ciEnv::ciEnv(Arena* arena) : _ciEnv_arena(mtCompiler) {
    
}
```

4. 而ciEnv 的单参构造只有这一个函数