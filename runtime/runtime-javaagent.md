# java agent 机制

## 样例

```shell
-javaagent:./libs/classReloader.jar
```

## 参数解析

可以看到参数最终保存到了 _agentList 中

```c++
jint Arguments::parse_each_vm_init_arg(const JavaVMInitArgs* args, bool* patch_mod_javabase, JVMFlag::Flags origin) {
    const char* tail;
    for (int index = 0; index < args->nOptions; index++) {
        const JavaVMOption* option = args->options + index;
        if (match_option(option, "-javaagent:", &tail)) {
            if (tail != NULL) {
                size_t length = strlen(tail) + 1;
                char *options = NEW_C_HEAP_ARRAY(char, length, mtArguments);
                jio_snprintf(options, length, "%s", tail);
                add_instrument_agent("instrument", options, false);
            }
        }
    }
    
}
AgentLibraryList Arguments::_agentList;
void Arguments::add_instrument_agent(const char* name, char* options, bool absolute_path) {
    _agentList.add(new AgentLibrary(name, options, absolute_path, NULL, true));
}
```

## _agentList 使用

```c++
static AgentLibraryList _agentList;
static AgentLibrary* agents()             {
    return _agentList.first(); 
}

void Threads::create_vm_init_agents() {
    extern struct JavaVM_ main_vm;
    AgentLibrary* agent;
    for (agent = Arguments::agents(); agent != NULL; agent = agent->next()) {
        OnLoadEntry_t  on_load_entry = lookup_agent_on_load(agent);
        if (on_load_entry != NULL) {
            // Invoke the Agent_OnLoad function
            jint err = (*on_load_entry)(&main_vm, agent->options(), NULL);
        }
    }
}
```

on_load_entry 真正的方法入口

```c++
JNIEXPORT jint JNICALL
DEF_Agent_OnLoad(JavaVM *vm, char *tail, void * reserved) {
    // tail 对应了 ：后面的参数
    if (parseArgumentTail(tail, &jarfile, &options) != 0) {
        JPLISInitializationError initerror;
        initerror = createNewJPLISAgent(vm, &agent);
    }
}
```

## 创建 JPLISAgent

```c++
enum{
    JVMTI_VERSION_1_1 = 0x30010100,
};
JPLISInitializationError
createNewJPLISAgent(JavaVM * vm, JPLISAgent **agent_ptr) {
    jvmtiEnv *               jvmtienv        = NULL;
    jint                     jnierror        = JNI_OK;
    jnierror = (*vm)->GetEnv(  vm, (void **) &jvmtienv, JVMTI_VERSION_1_1);
    // 现在 jvmtienv 指向了 JvmtiEnv 的 _jvmti_external
    
    JPLISAgent * agent = allocateJPLISAgent(jvmtienv);
    initerror = initializeJPLISAgent(  agent, vm, jvmtienv);
    *agent_ptr = agent;
    return initerror;
}
```

### GetEnv 调用

```c++
jint JNICALL jni_GetEnv(JavaVM *vm, void **penv, jint version) {
    jint ret = JNI_ERR;
    if (JniExportedInterface::GetExportedInterface(vm, penv, version, &ret)) {
        return ret;
    }
}
```

```c++
class JniExportedInterface {
    static bool GetExportedInterface(JavaVM* vm, void** penv, jint version, jint* iface) {
        if (JvmtiExport::is_jvmti_version(version)) {
            // 条件是 true
            *iface = JvmtiExport::get_jvmti_interface(vm, penv, version);
            return true;
        }
        return false;
    }
};
```

```c++
jint
JvmtiExport::get_jvmti_interface(JavaVM *jvm, void **penv, jint version) {
    if (JvmtiEnv::get_phase() == JVMTI_PHASE_ONLOAD) {
        JvmtiEnv *jvmti_env = JvmtiEnv::create_a_jvmti(version);
        *penv = jvmti_env->jvmti_external();
        return JNI_OK;
    }
}
```

```c++
JvmtiEnv*
JvmtiEnv::create_a_jvmti(jint version) {
    return new JvmtiEnv(version);
}

class JvmtiEnv : public JvmtiEnvBase {
    jvmtiEnv* jvmti_external() {
        return &_jvmti_external; 
    };
};

class JvmtiEnvBase : public CHeapObj<mtInternal> {
    jvmtiEnv _jvmti_external;
    
};
JvmtiEnvBase::JvmtiEnvBase(jint version) : _env_event_enable() {
    _jvmti_external.functions = TraceJVMTI != NULL ? &jvmtiTrace_Interface : &jvmti_Interface;
}
```
