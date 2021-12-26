# adaptive_young_list_length

该代码用于设置是否动态调整年轻代的大小，默认情况下是 true，当设置了

## 相关代码

```c++
class G1YoungGenSizer {
    bool adaptive_young_list_length() const {
        return _adaptive_size;
    }
};
```

## 赋值过程

```c++
G1YoungGenSizer::G1YoungGenSizer() : _sizer_kind(SizerDefaults), 
        // _adaptive_size 的默认值是 true，在 NewRatio 参数生效之后会设为 false
        _adaptive_size(true),
        _min_desired_young_length(0), _max_desired_young_length(0) {
    // 参数 NewRatio 是否进行了设置, 默认值是 2
    if (FLAG_IS_CMDLINE(NewRatio)) {
        if (FLAG_IS_CMDLINE(NewSize) || FLAG_IS_CMDLINE(MaxNewSize)) {
            // 如果设置了 NewSize 或 MaxNewSize，则 NewRatio 会被覆盖
            log_warning(gc, ergo)("-XX:NewSize and -XX:MaxNewSize override -XX:NewRatio");
        } else {
            _sizer_kind = SizerNewRatio;
            // 由于限定了年轻代的比例，所以大小无法自适应
            _adaptive_size = false;
            return;
        }
    }
    if (FLAG_IS_CMDLINE(NewSize)) {
        // 如果设置了初始的年轻代大小
        // 计算一下应该初始分配多少个 region
        _min_desired_young_length = MAX2((uint) (NewSize / HeapRegion::GrainBytes), 1U);
        if (FLAG_IS_CMDLINE(MaxNewSize)) {
            // 如果设置了最大的年轻代大小
            // 计算一下最多有几个年轻代的 region
            _max_desired_young_length = MAX2((uint) (MaxNewSize / HeapRegion::GrainBytes), 1U);
            // 当前的策略是设置了最大和初始年轻代大小
            _sizer_kind = SizerMaxAndNewSize;
            // 只要初始值和最大值不一样，则就是年轻代自适应大小
            _adaptive_size = _min_desired_young_length != _max_desired_young_length;
        } else {
            _sizer_kind = SizerNewSizeOnly;
        }
    } else if (FLAG_IS_CMDLINE(MaxNewSize)) {
        _max_desired_young_length = MAX2((uint) (MaxNewSize / HeapRegion::GrainBytes), 1U);
        _sizer_kind = SizerMaxNewSizeOnly;
    }
}
```

