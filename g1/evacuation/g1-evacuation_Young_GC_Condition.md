# Young GC 的触发条件

## 相关方法

<details open>
<summary>相关代码</summary>

```c++
HeapWord *G1CollectedHeap::attempt_allocation_slow(size_t word_size) {
    HeapWord *result = NULL;
    for (uint try_count = 1, gclocker_retry_count = 0; /* we'll return */; try_count += 1) {
        bool should_try_gc;
        uint gc_count_before;
        {
            MutexLockerEx x(Heap_lock);
            // 如果获取到 Heap_lock 会进入到这里
            // 下面代码会尝试在 heap 的 eden 区申请一块内存，大小是 word_size。
            // 如果现有的 eden 区不满足分配，会尝试申请激活一个新的 eden region。
            // 能否申请成功，取决于一些条件
            result = _allocator->attempt_allocation_locked(word_size);
            if (result != NULL) {
                return result;
            }
            // 说明当前的 eden 区满了，所以走到了这里
            // TODO: GCLocker 这个还没弄明白，但可以确认一点，为真的概率不大
            // 我猜一下下面的逻辑。如果上一次 Young GC 被 GCLocker 打断了
            // 而且还满足了临时扩充 eden 区的条件，会走下面的强制分配方法
            if (GCLocker::is_active_and_needs_gc() && g1_policy()->can_expand_young_list()) {
                result = _allocator->attempt_allocation_force(word_size);
                if (result != NULL) {
                    return result;
                }
            }
            should_try_gc = !GCLocker::needs_gc();
            gc_count_before = total_collections();
        }
        // 如果上一次的 Young GC 没有被 GCLocker 打断，则这里为真
        if (should_try_gc) {
            bool succeeded;
            // ————————————————————————————————————— 同步执行一次 GC ——————————————————————————————————
            result = do_collection_pause(word_size, gc_count_before, &succeeded, GCCause::_g1_inc_collection_pause);
            // ————————————————————————————————————————————————————————————————————————————————————————————————————
            if (result != NULL) {
                return result;
            }
            // GC 执行成功了，但依然没有足够空间分配 word_size 的大小
            if (succeeded) {
                return NULL;
            }
        } else {
            // GCLockerRetryAllocationCount 的默认值是 2
            if (gclocker_retry_count > GCLockerRetryAllocationCount) {
                return NULL;
            }
            GCLocker::stall_until_clear();
            gclocker_retry_count += 1;
        }
        size_t dummy = 0;
        // 尝试普通分配，以下是官方解释
        // 如果我们没有成功调度一次 GC（因为另一个线程打败了我们）或者我们由于 GC 锁定器而停止，我们可以到达这里。 
        // 在任何一种情况下，我们都应该重试分配尝试，以防另一个线程成功执行收集并回收足够的空间。 
        // 我们在这里进行第一次尝试（不持有 Heap_lock），后续尝试将在下一次循环迭代开始时（在获取 Heap_lock 之后）。 
        result = _allocator->attempt_allocation(word_size, word_size, &dummy);
        if (result != NULL) {
            return result;
        }
    }
    return NULL;
}
```

</details>

## 调用 Young GC 的路径

<details>
<summary>路径</summary>

```c++
inline HeapWord* G1CollectedHeap::attempt_allocation(size_t min_word_size, size_t desired_word_size, size_t* actual_word_size) {
    // 先尝试在 TLAB 中分配对象
    HeapWord* result = _allocator->attempt_allocation(min_word_size, desired_word_size, actual_word_size);
    if (result == NULL) {
        // 分配失败
        *actual_word_size = desired_word_size;
        // 尝试慢分配 (因为分配过程涉及到锁，甚至有引发 GC 的可能)
        result = attempt_allocation_slow(desired_word_size);
    }
}
```

### 调用分支一

<details>
<summary>分支代码</summary>

```c++
HeapWord* G1CollectedHeap::allocate_new_tlab(size_t min_size, size_t requested_size, size_t* actual_size) {
      return attempt_allocation(min_size, requested_size, actual_size);
}
```

```c++
HeapWord *MemAllocator::allocate_inside_tlab_slow(Allocation &allocation) const {
    HeapWord *mem = NULL;
    ThreadLocalAllocBuffer &tlab = _thread->tlab();
    if (ThreadHeapSampler::enabled()) {
        tlab.set_back_allocation_end();
        mem = tlab.allocate(_word_size);
        if (mem != NULL) {
            allocation._tlab_end_reset_for_sample = true;
            return mem;
        }
    }
    if (tlab.free() > tlab.refill_waste_limit()) {
        tlab.record_slow_allocation(_word_size);
        return NULL;
    }
    size_t new_tlab_size = tlab.compute_size(_word_size);
    tlab.clear_before_allocation();
    if (new_tlab_size == 0) {
        return NULL;
    }
    size_t min_tlab_size = ThreadLocalAllocBuffer::compute_min_size(_word_size);
    mem = _heap->allocate_new_tlab(min_tlab_size, new_tlab_size, &allocation._allocated_tlab_size);
    if (mem == NULL) {
        return NULL;
    }
    tlab.fill(mem, mem + _word_size, allocation._allocated_tlab_size);
    return mem;
}
```

```c++
HeapWord* MemAllocator::allocate_inside_tlab(Allocation& allocation) const {
    HeapWord* mem = _thread->tlab().allocate(_word_size);
    if (mem != NULL) {
        return mem;
    }
    return allocate_inside_tlab_slow(allocation);
}
```

</details>

### 调用分支二

<details>
<summary>分支代码</summary>

```c++
HeapWord* G1CollectedHeap::mem_allocate(size_t word_size, bool*  gc_overhead_limit_was_exceeded) {
    if (is_humongous(word_size)) {
        return attempt_allocation_humongous(word_size);
    }
    size_t dummy = 0;
    return attempt_allocation(word_size, word_size, &dummy);
}
```

```c++
HeapWord *MemAllocator::allocate_outside_tlab(Allocation &allocation) const {
    allocation._allocated_outside_tlab = true;
    HeapWord *mem = _heap->mem_allocate(_word_size, &allocation._overhead_limit_exceeded);
    if (mem == NULL) {
        return mem;
    }
    size_t size_in_bytes = _word_size * HeapWordSize;
    _thread->incr_allocated_bytes(size_in_bytes);
    return mem;
}
```

</details>

### 合并调用

<details>
<summary>解析</summary>

```c++
HeapWord* MemAllocator::mem_allocate(Allocation& allocation) const {
    if (UseTLAB) {
        HeapWord* result = allocate_inside_tlab(allocation);
        if (result != NULL) {
            return result;
        }
    }
    return allocate_outside_tlab(allocation);
}
```

```c++
oop MemAllocator::allocate() const {
    oop obj = NULL;
    {
        Allocation allocation(*this, &obj);
        HeapWord *mem = mem_allocate(allocation);
        if (mem != NULL) {
            obj = initialize(mem);
        }
    }
    return obj;
}
```

</details>

</details>

## attempt_allocation_slow() 相关信息

### attempt_allocation_locked() 方法解析

### attempt_allocation_force() 方法解析

### do_collection_pause() 方法解析

### attempt_allocation() 方法解析
