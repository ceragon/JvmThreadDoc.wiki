# num_alloc_rate_ms

## 代码内容

以下是代码的内容，涉及两个问题。_alloc_rate_ms_seq 是什么？num() 返回了什么?

```c++
int G1Analytics::num_alloc_rate_ms() const {
  return _alloc_rate_ms_seq->num();
}
```

## _alloc_rate_ms_seq 是什么

以下 _alloc_rate_ms_seq 的赋值代码，它是 `TruncatedSeq` 类的对象.其中传参 `TruncatedSeqLength` 是个常亮,值是 10.

```c++
G1Analytics::G1Analytics(const G1Predictions* predictor) :
    _alloc_rate_ms_seq(new TruncatedSeq(TruncatedSeqLength)){
    
};
```

## num() 内容

```c++
int num() const { return _num; }
```

### 赋值代码

以下是对 _num 赋值的代码，其中 _length 就是 TruncatedSeqLength = 10

1. 调用 add() 之后会让 _num 增加

```c++
void TruncatedSeq::add(double val) {
    if (_num < _length)
        ++_num;
}
```

2. 通过下面的方法调用上面的 add() 方法

```c++
void G1Analytics::report_alloc_rate_ms(double alloc_rate) {
    _alloc_rate_ms_seq->add(alloc_rate);
}
```

3. d

```c++
void G1Policy::record_collection_pause_end(double pause_time_ms, size_t cards_scanned, size_t heap_used_bytes_before_gc) {
    double app_time_ms = (phase_times()->cur_collection_start_sec() * 1000.0 - _analytics->prev_collection_pause_end_ms());
    uint regions_allocated = _collection_set->eden_region_length();
    double alloc_rate_ms = (double) regions_allocated / app_time_ms;
    _analytics->report_alloc_rate_ms(alloc_rate_ms);
}
```