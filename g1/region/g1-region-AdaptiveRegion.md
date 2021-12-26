# G1 young region 大小

## 相关代码

以下代码是用户线程申请分配一个新的年轻代 region，如果超过年轻代的极限就会申请失败。而极限值就是 _young_list_target_length，后续的讨论会围绕这个值展开。

```c++
bool G1Policy::should_allocate_mutator_region() const {
  uint young_list_length = _g1h->young_regions_count();
  uint young_list_target_length = _young_list_target_length;
  return young_list_length < young_list_target_length;
}
```

## _young_list_target_length

_young_list_target_length 的唯一赋值位置如下，需要查看两个事情。1、该方法的调用链.2、young_list_target_lengths() 内容是什么

```c++
uint G1Policy::update_young_list_target_length(size_t rs_lengths) {
  YoungTargetLengths young_lengths = young_list_target_lengths(rs_lengths);
  // —————————————————————————————————————————————
  _young_list_target_length = young_lengths.first;
  // —————————————————————————————————————————————
  return young_lengths.second;
}
```

## young_list_target_lengths() 内容

主体内容如下:

```c++
G1Policy::YoungTargetLengths G1Policy::young_list_target_lengths(size_t rs_lengths) const {
  YoungTargetLengths result;
  // survivor 区的当前 region 长度
  const uint base_min_length = _g1h->survivor_regions_count();
  // —————————————————————————— 相关解读在下面 ————————————————————————————————————————
  uint desired_min_length = calculate_young_list_desired_min_length(base_min_length);
  // ——————————————————————————————————————————————————————————————————————————————
  uint absolute_min_length = base_min_length + MAX2(_g1h->eden_regions_count(), (uint)1);
  desired_min_length = MAX2(desired_min_length, absolute_min_length);
  uint desired_max_length = calculate_young_list_desired_max_length();
  uint young_list_target_length = 0;
  if (adaptive_young_list_length()) {
    if (collector_state()->in_young_only_phase()) {
      young_list_target_length =
                        calculate_young_list_target_length(rs_lengths,
                                                           base_min_length,
                                                           desired_min_length,
                                                           desired_max_length);
    }
  } else {
    young_list_target_length = _young_list_fixed_length;
  }
  result.second = young_list_target_length;
  uint absolute_max_length = 0;
  if (_free_regions_at_end_of_collection > _reserve_regions) {
    absolute_max_length = _free_regions_at_end_of_collection - _reserve_regions;
  }
  if (desired_max_length > absolute_max_length) {
    desired_max_length = absolute_max_length;
  }
  if (young_list_target_length > desired_max_length) {
    young_list_target_length = desired_max_length;
  }
  if (young_list_target_length < desired_min_length) {
    young_list_target_length = desired_min_length;
  }
  result.first = young_list_target_length;
  return result;
}
```

### calculate_young_list_desired_min_length()

```c++
uint G1Policy::calculate_young_list_desired_min_length(uint base_min_length) const {
    // 参数 base_min_length 是当前 survivor 区的个数
  uint desired_min_length = 0;
  // ————————— 相关解读如下 ———————————
  if (adaptive_young_list_length()) {
  // ————————————————————————————————
      // 如果年轻代大小是是自适应的
    if (_analytics->num_alloc_rate_ms() > 3) {
      double now_sec = os::elapsedTime();
      double when_ms = _mmu_tracker->when_max_gc_sec(now_sec) * 1000.0;
      double alloc_rate_ms = _analytics->predict_alloc_rate_ms();
      desired_min_length = (uint) ceil(alloc_rate_ms * when_ms);
    }
  }
  desired_min_length += base_min_length;
  return MAX2(_young_gen_sizer.min_desired_young_length(), desired_min_length);
}
```

#### adaptive_young_list_length()

相关解读可以查看 [adaptive_young_list_length](g1-region-Adaptive_young_list_length)

#### num_alloc_rate_ms() 
