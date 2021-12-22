# Mixed GC 触发条件

## 条件

```c++
bool G1Policy::next_gc_should_be_mixed(const char* true_action_str, const char* false_action_str) const {
    // 已选择的集合是否为空
    if (cset_chooser()->is_empty()) {
        return false;
    }
    size_t reclaimable_bytes = cset_chooser()->remaining_reclaimable_bytes();
    double reclaimable_percent = reclaimable_bytes_percent(reclaimable_bytes);
    double threshold = (double) G1HeapWastePercent;
    if (reclaimable_percent <= threshold) {
        return false;
    }
    return true;
}
```

## cset 集合

### 添加 region

1. 添加

```c++
class CollectionSetChooser: public CHeapObj<mtGC> {
    GrowableArray<HeapRegion*> _regions;
    uint _end;
    size_t _remaining_reclaimable_bytes;
};
void CollectionSetChooser::add_region(HeapRegion* hr) {
    _regions.append(hr);
    _end++;
    _remaining_reclaimable_bytes += hr->reclaimable_bytes();
}
```

2. 继续

```c++
class CSetChooserParUpdater : public StackObj {
    void add_region(HeapRegion* hr) {
        _chooser->add_region(hr);
    }
};
```

3. 继续

```c++
class ParKnownGarbageHRClosure: public HeapRegionClosure {
    bool do_heap_region(HeapRegion* r) {
        // 解读在附录的 should_add() 中。 当前不是能正处于被分配的状态中。
        if (_cset_updater.should_add(r) && !_g1h->is_old_gc_alloc_region(r)) {
          _cset_updater.add_region(r);
        } else if (r->is_old()) {
          r->rem_set()->clear(true /* only_cardset */);
        }
        return false;
    }
};
```

4. 继续

```c++
class ParKnownGarbageTask: public AbstractGangTask {
    void work(uint worker_id) {
        ParKnownGarbageHRClosure par_known_garbage_cl(_hrSorted, _chunk_size);
        _g1h->heap_region_par_iterate_from_worker_offset(&par_known_garbage_cl, &_hrclaimer, worker_id);
    }
};
```

5. 继续

```c++
void CollectionSetChooser::rebuild(WorkGang* workers, uint n_regions) {
  clear();
  uint n_workers = workers->active_workers();
  // 计算每个工人处理多少个 region
  uint chunk_size = calculate_parallel_work_chunk_size(n_workers, n_regions);
  ParKnownGarbageTask par_known_garbage_task(this, chunk_size, n_workers);
  workers->run_task(&par_known_garbage_task);
  sort_regions();
}
```

6. 继续

```c++
void G1Policy::record_concurrent_mark_cleanup_end() {
    // num_regions() 取到的是当前 heap 已使用的总 region 个数
    cset_chooser()->rebuild(_g1h->workers(), _g1h->num_regions());
    bool mixed_gc_pending = next_gc_should_be_mixed("request mixed gcs", "request young-only gcs");
    collector_state()->set_in_young_gc_before_mixed(mixed_gc_pending);
}
```

7. 继续

```c++
void G1ConcurrentMark::cleanup() {
    _g1h->g1_policy()->record_concurrent_mark_cleanup_end();
}
```

8. 继续

```c++
class CMCleanup : public VoidClosure {
    void do_void(){
        _cm->cleanup();
    }
};
```

9. 继续

```c++
void G1ConcurrentMarkThread::run_service() {
    while (!should_terminate()) {
        CMCleanup cl_cl(_cm);
        VM_CGC_Operation op(&cl_cl, "Pause Cleanup");
        VMThread::execute(&op);    
    }
}
```

#### 附录

##### should_add()

简而言之，应该添加的是老年代的 region，且 region 内的存活对象空间占用比例必须低于 85%

```c++
bool CollectionSetChooser::should_add(HeapRegion* hr) const {
  return !hr->is_young() && // 非年轻代
         !hr->is_pinned() &&  // 非固定区域（例如：大对象 region）
         region_occupancy_low_enough_for_evac(hr->live_bytes()) && // region 内的存活对象空间占用低于阈值
         hr->rem_set()->is_complete();// remember set 不能正在更新
}
bool CollectionSetChooser::region_occupancy_low_enough_for_evac(size_t live_bytes) {
    // 存活对象的空间占用小于阈值才会纳入回收集合
  return live_bytes < mixed_gc_live_threshold_bytes();
}
static size_t mixed_gc_live_threshold_bytes() {
    // G1MixedGCLiveThresholdPercent 默认值 85。假设 region 大小是 1Mb，返回值是 891289 = 870Kb
    return HeapRegion::GrainBytes * (size_t) G1MixedGCLiveThresholdPercent / 100;
}
```

### 删除 region

1. 代码

```c++
HeapRegion* pop() {
    HeapRegion* hr = regions_at(_front);
    regions_at_put(_front, NULL);
    _remaining_reclaimable_bytes -= hr->reclaimable_bytes();
    _front += 1;
    return hr;
}
```

2. 继续

```c++
void G1CollectionSet::finalize_old_part(double time_remaining_ms) {
        // 必须处于 mixed gc 中
    if (collector_state()->in_mixed_phase()) {
        // 当前激活 region 总数的 8% 为下限
        const uint min_old_cset_length = _policy->calc_min_old_cset_length();
        // 当前激活 region 总数的 10% 为上限
        const uint max_old_cset_length = _policy->calc_max_old_cset_length();
        // 从集合中获取一个 region
        HeapRegion* hr = cset_chooser()->peek();
        while (hr != NULL) {
            // 每一次 mix gc 时，纳入到回收范围的老年代 region 有个数量上限
            if (old_region_length() >= max_old_cset_length) {
                break;
            }
            // 剩余待回收的空间大小
            size_t reclaimable_bytes = cset_chooser()->remaining_reclaimable_bytes();
            double reclaimable_percent = _policy->reclaimable_bytes_percent(reclaimable_bytes);
            double threshold = (double) G1HeapWastePercent;
            if (reclaimable_percent <= threshold) {
                break;
            }
            double predicted_time_ms = predict_region_elapsed_time_ms(hr);
            if (check_time_remaining) {
                if (predicted_time_ms > time_remaining_ms) {
                    if (old_region_length() >= min_old_cset_length) {
                        break;
                    }
                }
            } else {
                if (old_region_length() >= min_old_cset_length) {
                    break;
                }
            }
            cset_chooser()->pop();
            _g1h->old_set_remove(hr);
            add_old_region(hr);

            hr = cset_chooser()->peek();
        }
    }
}
```

#### 附录

##### reclaimable_bytes_percent()

```c++
double G1Policy::reclaimable_bytes_percent(size_t reclaimable_bytes) const {
    return percent_of(reclaimable_bytes, _g1h->capacity());
}
```