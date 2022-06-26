# jstat gc

## gc

### 整理

| name  | perf key                                                                                           ||
|-------|----------------------------------------------------------------------------------------------------|-----|
| S0C   | sun.gc.generation.0.space.1.capacity                                                               ||
| S1C   | sun.gc.generation.0.space.2.capacity                                                               ||
| S0U   | sun.gc.generation.0.space.1.used                                                                   |     |
| S1U   | sun.gc.generation.0.space.2.used                                                                   |     |
| EC    | sun.gc.generation.0.space.0.capacity                                                               ||
| EU    | sun.gc.generation.0.space.0.used                                                                   ||
| OC    | sun.gc.generation.1.space.0.capacity                                                               ||
| OU    | sun.gc.generation.1.space.0.used                                                                   ||
| MC    | sun.gc.metaspace.capacity                                                                          ||
| MU    | sun.gc.metaspace.used                                                                              ||
| CCSC  | sun.gc.compressedclassspace.capacity                                                               ||
| CCSU  | sun.gc.compressedclassspace.used                                                                   ||
| YGC   | sun.gc.collector.0.invocations                                                                     ||
| YGCT  | sun.gc.collector.0.time/sun.os.hrt.frequency                                                       ||
| FGC   | sun.gc.collector.1.invocations                                                                     ||
| FGCT  | sun.gc.collector.1.time/sun.os.hrt.frequency                                                       |     |
| CGC   | sun.gc.collector.2.invocations                                                                     ||
| CGCT  | sun.gc.collector.2.time/sun.os.hrt.frequency                                                       |
| GCT   | (sun.gc.collector.0.time + sun.gc.collector.1.time + sun.gc.collector.2.time)/sun.os.hrt.frequency ||

### gc 堆的统计

```c++
G1MonitoringSupport::G1MonitoringSupport(G1CollectedHeap* g1h) :
        _g1h(g1h){
    _young_collection_counters = new G1YoungGenerationCounters(this, "young");
    const char* young_collection_name_space = _young_collection_counters->name_space();
    //  name "generation.0.space.2"
    _from_counters = new HSpaceCounters(young_collection_name_space,
            "s0", 1 /* ordinal */,
            pad_capacity(0) /* max_capacity */,
            pad_capacity(0) /* init_capacity */); 
    //  name "generation.0.space.1"
    _to_counters = new HSpaceCounters(young_collection_name_space,
            "s1", 2 /* ordinal */,
            pad_capacity(overall_reserved()) /* max_capacity */,
            pad_capacity(survivor_space_committed()) /* init_capacity */);
    //  name "generation.0.space.0"
    _eden_counters = new HSpaceCounters(young_collection_name_space,
            "eden", 0 /* ordinal */,
            pad_capacity(overall_reserved()) /* max_capacity */,
            pad_capacity(eden_space_committed()) /* init_capacity */);
    
    
    _old_collection_counters = new G1OldGenerationCounters(this, "old");
    _old_space_counters = new HSpaceCounters(_old_collection_counters->name_space(),
            "space", 0 /* ordinal */,
            pad_capacity(overall_reserved()) /* max_capacity */,
            pad_capacity(old_space_committed()) /* init_capacity */);
}
    
```

#### young space 注册

```c++
G1YoungGenerationCounters::G1YoungGenerationCounters(G1MonitoringSupport* g1mm,
                                                     const char* name)
  : G1GenerationCounters(g1mm, name, 0 /* ordinal */, 3 /* spaces */,
               G1MonitoringSupport::pad_capacity(0, 3) /* min_capacity */,
               G1MonitoringSupport::pad_capacity(g1mm->young_gen_max(), 3),
               G1MonitoringSupport::pad_capacity(0, 3) /* curr_capacity */) {
}
G1GenerationCounters::G1GenerationCounters(G1MonitoringSupport* g1mm,
                                           const char* name,
                                           int ordinal, int spaces,
                                           size_t min_capacity,
                                           size_t max_capacity,
                                           size_t curr_capacity)
  : GenerationCounters(name, ordinal, spaces, min_capacity,
                       max_capacity, curr_capacity), _g1mm(g1mm) {
}
GenerationCounters::GenerationCounters(const char* name,
                                       int ordinal, int spaces,
                                       size_t min_capacity, size_t max_capacity,
                                       size_t curr_capacity)
              : _virtual_space(NULL) {
    initialize(name, ordinal, spaces, min_capacity, max_capacity, curr_capacity);
}
void GenerationCounters::initialize(const char* name, int ordinal, int spaces,
                                    size_t min_capacity, size_t max_capacity,
                                    size_t curr_capacity) {
    // ordinal 的值是 0
    const char* cns = PerfDataManager::name_space("generation", ordinal);
    cname = PerfDataManager::counter_name(_name_space, "spaces");
    PerfDataManager::create_constant(SUN_GC, cname, PerfData::U_None, spaces, CHECK);
    
    cname = PerfDataManager::counter_name(_name_space, "capacity");
    _current_size = PerfDataManager::create_variable(SUN_GC, cname, PerfData::U_Bytes,
                                       curr_capacity, CHECK);
}
```

#### old space 注册

```c++
G1OldGenerationCounters::G1OldGenerationCounters(G1MonitoringSupport* g1mm,
                                                 const char* name)
  : G1GenerationCounters(g1mm, name, 1 /* ordinal */, 1 /* spaces */,
               G1MonitoringSupport::pad_capacity(0) /* min_capacity */,
               G1MonitoringSupport::pad_capacity(g1mm->old_gen_max()),
               G1MonitoringSupport::pad_capacity(0) /* curr_capacity */) {
}
```

```c++
G1GenerationCounters::G1GenerationCounters(G1MonitoringSupport* g1mm,
                                           const char* name,
                                           int ordinal, int spaces,
                                           size_t min_capacity,
                                           size_t max_capacity,
                                           size_t curr_capacity)
  : GenerationCounters(name, ordinal, spaces, min_capacity,
                       max_capacity, curr_capacity), _g1mm(g1mm) {
}
```

### metaspace 统计

```c++
void MetaspaceCounters::initialize_performance_counters() {
    size_t min_capacity = 0;
    _perf_counters = new MetaspacePerfCounters("metaspace", min_capacity,
                                               capacity(), max_capacity(), used());
}
```

### 压缩类指针空间

```c++
void CompressedClassSpaceCounters::initialize_performance_counters() {
    const char* ns = "compressedclassspace";
    if (UseCompressedClassPointers) {
        size_t min_capacity = 0;
        _perf_counters = new MetaspacePerfCounters(ns, min_capacity, capacity(),
                                                 max_capacity(), used());
    } else {
        _perf_counters = new MetaspacePerfCounters(ns, 0, 0, 0, 0);
    }
}
```

### collector 统计

```c++
G1MonitoringSupport::G1MonitoringSupport(G1CollectedHeap* g1h) :
          _g1h(g1h){
    // YGC
    _incremental_collection_counters =
        new CollectorCounters("G1 incremental collections", 0);
    // FGC
    _full_collection_counters =
        new CollectorCounters("G1 stop-the-world full collections", 1);
    // CGC
    _conc_collection_counters =
        new CollectorCounters("G1 stop-the-world phases", 2);
}
```