# G1 的暂停开始时间控制

## 相关代码
<details open>

```c++
double G1MMUTrackerQueue::when_sec(double current_time, double pause_time) {
    // 先说下两个参数，分别是当前的时间(单位s)和参数 MaxGCPauseMillis 的秒值(根据上面的方法 max_gc_time() 得知)
    // 根据上文，这里的 adjusted_pause_time 就是 max_gc_time()
  double adjusted_pause_time = (pause_time > max_gc_time()) ? max_gc_time() : pause_time;
  // 可以理解为如果立即开始暂停，最早什么时候结束
  double earliest_end = current_time + adjusted_pause_time;
  // _time_slice 是参数 GCPauseIntervalMillis 的秒值，默认值是 201ms == 0.201s
  // 根据 GCPauseIntervalMillis(暂停间隔) 算出来应该什么时候开始执行，limit 就是开始执行的时间
  double limit = earliest_end - _time_slice;
  
  double gc_time = calculate_gc_time(earliest_end);
  double diff = gc_time + adjusted_pause_time - max_gc_time();
  if (is_double_leq_0(diff))
    return 0.0;

  int index = _tail_index;
  while ( 1 ) {
    G1MMUTrackerQueueElem *elem = &_array[index];
    if (elem->end_time() > limit) {
      if (elem->start_time() > limit)
        diff -= elem->duration();
      else
        diff -= elem->end_time() - limit;
      if (is_double_leq_0(diff))
        return  elem->end_time() + diff + _time_slice - adjusted_pause_time - current_time;
    }
    index = trim_index(index+1);
    guarantee(index != trim_index(_head_index + 1), "should not go past head");
  }
}
```

</details>