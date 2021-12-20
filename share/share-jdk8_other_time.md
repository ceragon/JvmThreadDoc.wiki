# 分析 JDK8 版本 G1 GC 的 Other Time

## 问题

原始问题：[g1 gc 'Other' take a long time](https://stackoverflow.com/questions/69839072/g1-gc-other-take-a-long-time)
，为了防止链接实现，内容记录如下

### 文字

G1 gc 'Other' takes a long time. What is the most possible cause and how to solve it?

jvm params:

> -XX:+UseG1GC -XX:MaxGCPauseMillis=10 -Xmx2048m -Xms2048m -Xss512k -XX:NewRatio=2 -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m -XX:ReservedCodeCacheSize=256m -XX:InitialCodeCacheSize=256m -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -XX:+PrintGCDateStamps -XX:+PrintHeapAtGC -XX:+PrintTenuringDistribution -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=128M -Xloggc:/med/log/mall-product.gc.log -XX:+HeapDumpOnOutOfMemoryError

```text
2021-11-04T12:37:22.250+0800: 96601.445: [GC pause (G1 Evacuation Pause) (young)
Desired survivor size 45088768 bytes, new threshold 15 (max 15)
- age   1:    3170160 bytes,    3170160 total
- age   2:    1426024 bytes,    4596184 total
- age   3:     396136 bytes,    4992320 total
- age   4:      67992 bytes,    5060312 total
- age   5:     123112 bytes,    5183424 total
- age   6:      64320 bytes,    5247744 total
- age   7:      75640 bytes,    5323384 total
- age   8:      56656 bytes,    5380040 total
- age   9:      87560 bytes,    5467600 total
- age  10:      79568 bytes,    5547168 total
- age  11:      34016 bytes,    5581184 total
- age  12:      47432 bytes,    5628616 total
- age  13:     115944 bytes,    5744560 total
- age  14:     133456 bytes,    5878016 total
- age  15:     477016 bytes,    6355032 total
, 0.1573301 secs]
   [Parallel Time: 12.2 ms, GC Workers: 4]
      [GC Worker Start (ms): Min: 96601587.8, Avg: 96601587.9, Max: 96601587.9, Diff: 0.1]
      [Ext Root Scanning (ms): Min: 4.0, Avg: 4.3, Max: 4.7, Diff: 0.7, Sum: 17.1]
      [Update RS (ms): Min: 2.0, Avg: 2.1, Max: 2.1, Diff: 0.0, Sum: 8.3]
         [Processed Buffers: Min: 30, Avg: 38.5, Max: 46, Diff: 16, Sum: 154]
      [Scan RS (ms): Min: 0.9, Avg: 0.9, Max: 1.0, Diff: 0.1, Sum: 3.6]
      [Code Root Scanning (ms): Min: 0.0, Avg: 0.0, Max: 0.0, Diff: 0.0, Sum: 0.0]
      [Object Copy (ms): Min: 4.3, Avg: 4.7, Max: 5.0, Diff: 0.7, Sum: 19.0]
      [Termination (ms): Min: 0.0, Avg: 0.0, Max: 0.0, Diff: 0.0, Sum: 0.0]
         [Termination Attempts: Min: 1, Avg: 1.0, Max: 1, Diff: 0, Sum: 4]
      [GC Worker Other (ms): Min: 0.0, Avg: 0.1, Max: 0.1, Diff: 0.1, Sum: 0.3]
      [GC Worker Total (ms): Min: 12.0, Avg: 12.1, Max: 12.1, Diff: 0.1, Sum: 48.3]
      [GC Worker End (ms): Min: 96601599.9, Avg: 96601599.9, Max: 96601600.0, Diff: 0.1]
   [Code Root Fixup: 0.0 ms]
   [Code Root Purge: 0.0 ms]
   [Clear CT: 0.3 ms]
   [Other: 144.8 ms]
      [Choose CSet: 0.0 ms]
      [Ref Proc: 1.3 ms]
      [Ref Enq: 0.1 ms]
      [Redirty Cards: 0.1 ms]
      [Humongous Register: 0.1 ms]
      [Humongous Reclaim: 0.0 ms]
      [Free CSet: 0.7 ms]
   [Eden: 674.0M(674.0M)->0.0B(674.0M) Survivors: 8192.0K->8192.0K Heap: 1430.5M(2048.0M)->756.7M(2048.0M)]
Heap after GC invocations=2670 (full 0):
 garbage-first heap   total 2097152K, used 774853K [0x0000000080000000, 0x0000000080104000, 0x0000000100000000)
  region size 1024K, 8 young (8192K), 8 survivors (8192K)
 Metaspace       used 133822K, capacity 141304K, committed 141440K, reserved 1173504K
  class space    used 16174K, capacity 17421K, committed 17536K, reserved 1048576K
}
 [Times: user=0.05 sys=0.00, real=0.16 secs] 
{Heap before GC invocations=2670 (full 0):
 garbage-first heap   total 2097152K, used 1465029K [0x0000000080000000, 0x0000000080104000, 0x0000000100000000)
  region size 1024K, 682 young (698368K), 8 survivors (8192K)
 Metaspace       used 133824K, capacity 141304K, committed 141440K, reserved 1173504K
  class space    used 16174K, capacity 17421K, committed 17536K, reserved 1048576K
```

## GC 的时间信息整理如下

### 汇总信息

- GC 的总耗时 157.3301ms
- Other 的耗时 144.8ms
- 两者相差 12.5301ms

### 差值信息

1. 源码如下

```c++
void G1GCPhaseTimes::print(double pause_time_sec) {
    double misc_time_ms = pause_time_sec * MILLIUNITS - accounted_time_ms();
    print_stats(1, "Other", misc_time_ms);
}
double G1GCPhaseTimes::accounted_time_ms() {
    double misc_time_ms = _root_region_scan_wait_time_ms;
    misc_time_ms += _cur_collection_par_time_ms;
    misc_time_ms += _cur_collection_code_root_fixup_time_ms;
    misc_time_ms += _cur_strong_code_root_purge_time_ms;
    if (G1StringDedup::is_enabled()) {
      misc_time_ms += _cur_string_dedup_fixup_time_ms;
    }
    misc_time_ms += _cur_clear_ct_time_ms;
    return misc_time_ms;
}
```

2. 涉及相关变量及耗时的整理如下

| 日志名称                   | 变量名称                                    | 耗时(ms) |
|--------------------------|-----------------------------------------|--------|
| Root Region Scan Waiting | _root_region_scan_wait_time_ms          | 0      |
| Parallel Time            | _cur_collection_par_time_ms             | 12.2   |
| Code Root Fixup          | _cur_collection_code_root_fixup_time_ms | 0.0    |
| Code Root Purge          | _cur_strong_code_root_purge_time_ms     | 0.0    |
| String Dedup Fixup       | _cur_string_dedup_fixup_time_ms         | 0      |
| Clear CT                 | _cur_clear_ct_time_ms                   | 0.3    |
| 合计                      |                                         | 12.5                                    |

3. 合计耗时 12.5ms，与上一步的差值 12.5301ms 基本吻合。日志中剩余时间统计如下

| 日志名称               | 变量名称                                                                          | 耗时(ms) |
|--------------------|-------------------------------------------------------------------------------|--------|
| Choose CSet        | _recorded_young_cset_choice_time_ms + _recorded_non_young_cset_choice_time_ms | 0.0    |
| Ref Proc           | _cur_ref_proc_time_ms                                                         | 1.3    |
| Ref Enq            | _cur_ref_enq_time_ms                                                          | 0.1    |
| Redirty Cards      | _recorded_redirty_logged_cards_time_ms                                        | 0.1    |
| Humongous Register | _cur_fast_reclaim_humongous_register_time_ms                                  | 0.1    |
| Humongous Reclaim  | _cur_fast_reclaim_humongous_time_ms                                           | 0.0    |
| Free CSet          | _recorded_young_free_cset_time_ms + _recorded_non_young_free_cset_time_ms     | 0.7    |
| 合计                |                                                                               | 2.3    |



## do_collection_pause_at_safepoint 解析
1. 如果想定位 Other 中包含哪些步骤，首先需要知道 pause_time_sec 的赋值

```c++
bool G1CollectedHeap::do_collection_pause_at_safepoint(double target_pause_time_ms) {
    double pause_start_sec = os::elapsedTime();
    // 省略中间代码
    log_gc_footer(os::elapsedTime() - pause_start_sec);
}
```

2. 可以看到 pause_time_sec 涵盖了 GC 的主要工作
```c++
bool G1CollectedHeap::do_collection_pause_at_safepoint(double target_pause_time_ms) {
    g1_policy()->phase_times()->note_gc_start(active_workers, mark_in_progress());
    log_gc_header();

    TraceCollectorStats tcs(g1mm()->incremental_collection_counters());
    TraceMemoryManagerStats tms(false /* fullGC */, gc_cause(),
                                yc_type() == Mixed /* allMemoryPoolsAffected */);
    if (!G1StressConcRegionFreeing) {
      append_secondary_free_list_if_not_empty_with_lock();
    }
    { // Call to jvmpi::post_class_unload_events must occur outside of active GC
      IsGCActiveMark x;
      gc_prologue(false);
      increment_total_collections(false /* full gc */);
      increment_gc_time_stamp();
      if (VerifyRememberedSets) {
        if (!VerifySilently) {
          gclog_or_tty->print_cr("[Verifying RemSets before GC]");
        }
        VerifyRegionRemSetClosure v_cl;
        heap_region_iterate(&v_cl);
      }
      verify_before_gc();
      check_bitmaps("GC Start");
      COMPILER2_PRESENT(DerivedPointerTable::clear());
      ref_processor_stw()->enable_discovery(true /*verify_disabled*/,
                                            true /*verify_no_refs*/);
      {
        NoRefDiscovery no_cm_discovery(ref_processor_cm());
        _allocator->release_mutator_alloc_region();
        _hr_printer.start_gc(false /* full */, (size_t) total_collections());
        double sample_start_time_sec = os::elapsedTime();
#if YOUNG_LIST_VERBOSE
        gclog_or_tty->print_cr("\nBefore recording pause start.\nYoung_list:");
        _young_list->print();
        g1_policy()->print_collection_set(g1_policy()->inc_cset_head(), gclog_or_tty);
#endif // YOUNG_LIST_VERBOSE
        g1_policy()->record_collection_pause_start(sample_start_time_sec, *_gc_tracer_stw);
        double scan_wait_start = os::elapsedTime();
        bool waited = _cm->root_regions()->wait_until_scan_finished();
        double wait_time_ms = 0.0;
        if (waited) {
          double scan_wait_end = os::elapsedTime();
          wait_time_ms = (scan_wait_end - scan_wait_start) * 1000.0;
        }
        g1_policy()->phase_times()->record_root_region_scan_wait_time(wait_time_ms);
#if YOUNG_LIST_VERBOSE
        gclog_or_tty->print_cr("\nAfter recording pause start.\nYoung_list:");
        _young_list->print();
#endif // YOUNG_LIST_VERBOSE
        if (g1_policy()->during_initial_mark_pause()) {
          concurrent_mark()->checkpointRootsInitialPre();
        }
#if YOUNG_LIST_VERBOSE
        gclog_or_tty->print_cr("\nBefore choosing collection set.\nYoung_list:");
        _young_list->print();
        g1_policy()->print_collection_set(g1_policy()->inc_cset_head(), gclog_or_tty);
#endif // YOUNG_LIST_VERBOSE
        g1_policy()->finalize_cset(target_pause_time_ms, evacuation_info);
        g1_rem_set()->cleanupHRRS();
        register_humongous_regions_with_in_cset_fast_test();
        _cm->note_start_of_gc();
        _cm->verify_no_cset_oops();
        if (_hr_printer.is_active()) {
          HeapRegion* hr = g1_policy()->collection_set();
          while (hr != NULL) {
            _hr_printer.cset(hr);
            hr = hr->next_in_collection_set();
          }
        }
#ifdef ASSERT
        VerifyCSetClosure cl;
        collection_set_iterate(&cl);
#endif // ASSERT
        setup_surviving_young_words();
        _allocator->init_gc_alloc_regions(evacuation_info);
        evacuate_collection_set(evacuation_info);
        free_collection_set(g1_policy()->collection_set(), evacuation_info);
        eagerly_reclaim_humongous_regions();
        g1_policy()->clear_collection_set();
        cleanup_surviving_young_words();
        g1_policy()->start_incremental_cset_building();
        clear_cset_fast_test();
        _young_list->reset_sampled_info();
#if YOUNG_LIST_VERBOSE
        gclog_or_tty->print_cr("Before recording survivors.\nYoung List:");
        _young_list->print();
#endif // YOUNG_LIST_VERBOSE
        g1_policy()->record_survivor_regions(_young_list->survivor_length(),
                                             _young_list->first_survivor_region(),
                                             _young_list->last_survivor_region());
        _young_list->reset_auxilary_lists();
        if (evacuation_failed()) {
          _allocator->set_used(recalculate_used());
          uint n_queues = MAX2((int)ParallelGCThreads, 1);
          for (uint i = 0; i < n_queues; i++) {
            if (_evacuation_failed_info_array[i].has_failed()) {
              _gc_tracer_stw->report_evacuation_failed(_evacuation_failed_info_array[i]);
            }
          }
        } else {
          _allocator->increase_used(g1_policy()->bytes_copied_during_gc());
        }
        if (g1_policy()->during_initial_mark_pause()) {
          concurrent_mark()->checkpointRootsInitialPost();
          set_marking_started();
        }
        allocate_dummy_regions();
#if YOUNG_LIST_VERBOSE
        gclog_or_tty->print_cr("\nEnd of the pause.\nYoung_list:");
        _young_list->print();
        g1_policy()->print_collection_set(g1_policy()->inc_cset_head(), gclog_or_tty);
#endif // YOUNG_LIST_VERBOSE
        _allocator->init_mutator_alloc_region();
        {
          size_t expand_bytes = g1_policy()->expansion_amount();
          if (expand_bytes > 0) {
            size_t bytes_before = capacity();
            if (!expand(expand_bytes)) {
            }
          }
        }
        _cm->verify_no_cset_oops();
        _cm->note_end_of_gc();
        double sample_end_time_sec = os::elapsedTime();
        double pause_time_ms = (sample_end_time_sec - sample_start_time_sec) * MILLIUNITS;
}
```