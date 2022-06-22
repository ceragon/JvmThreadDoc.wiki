# invokeDynamic params

## 参数的赋值

```c++
class ConstantPoolCache: public MetaspaceObj {
    OopHandle            _resolved_references;
    Array<u2>*           _reference_map;
    void set_resolved_references(OopHandle s) {
        _resolved_references = s; 
    }
};
```

调用过程

```c++
class ConstantPool : public Metadata {
    ConstantPoolCache*   _cache;
    void set_resolved_references(OopHandle s) {
        _cache->set_resolved_references(s); 
    }
};
```

```c++
void ConstantPool::initialize_resolved_references(ClassLoaderData* loader_data,
                                                  const intStack& reference_map,
                                                  int constant_pool_map_length,
                                                  TRAPS) {
    // Initialized the resolved object cache.
    int map_length = reference_map.length();
    if (map_length > 0) {
        objArrayOop stom = oopFactory::new_objArray(SystemDictionary::Object_klass(), map_length, CHECK);
        Handle refs_handle (THREAD, (oop)stom);
        set_resolved_references(loader_data->add_handle(refs_handle));
    }
}
```

```c++
void Rewriter::make_constant_pool_cache(TRAPS) {
    ClassLoaderData* loader_data = _pool->pool_holder()->class_loader_data();
    ConstantPoolCache* cache =
          ConstantPoolCache::allocate(loader_data, _cp_cache_map,
                                  _invokedynamic_cp_cache_map,
                                  _invokedynamic_references_map, CHECK);
    // 互相引用
    _pool->set_cache(cache);
    cache->set_constant_pool(_pool());
    
    _pool->initialize_resolved_references(loader_data, _resolved_references_map,
                                        _resolved_reference_limit,
                                        THREAD);
}
```

```c++
class Rewriter: public StackObj {
    InstanceKlass*      _klass;
    constantPoolHandle  _pool;
    Array<Method*>*     _methods;
    GrowableArray<int>  _cp_cache_map;  // for Methodref, Fieldref,
                                      // InterfaceMethodref and InvokeDynamic
    GrowableArray<int>  _reference_map; // maps from cp index to resolved_refs index (or -1)
    GrowableArray<int>  _resolved_references_map; // for strings, methodHandle, methodType
    GrowableArray<int>  _invokedynamic_references_map; // for invokedynamic resolved refs
    GrowableArray<int>  _method_handle_invokers;
    int                 _resolved_reference_limit;
    GrowableArray<int>      _invokedynamic_cp_cache_map;
};
Rewriter::Rewriter(InstanceKlass* klass, const constantPoolHandle& cpool, Array<Method*>* methods, TRAPS)
        :_klass(klass),
        _pool(cpool),
        _methods(methods),
        _cp_cache_map(initial_size: cpool->length() / 2),
        _invokedynamic_references_map(initial_size: cpool->length() / 2),
        _invokedynamic_cp_cache_map(initial_size: cpool->length() / 4) {
    make_constant_pool_cache(THREAD);
}
```

```c++
void Rewriter::rewrite(InstanceKlass* klass, TRAPS) {
    Rewriter     rw(klass, klass->constants(), klass->methods(), CHECK);
}
```

```c++
void InstanceKlass::rewrite_class(TRAPS) {
    Rewriter::rewrite(this, CHECK);
}
```

由此可知，当链接一个类的时候，就会触发上面的逻辑

```c++
bool InstanceKlass::link_class_impl(bool throw_verifyerror, TRAPS) {
    if (!is_linked()) {
        if (!is_rewritten()) {
            if (is_linked()) {
                return true;
            }
            rewrite_class(CHECK_false);
        }
    }
}
```