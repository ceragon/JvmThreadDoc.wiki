# native code hashCode

```c++
static inline intptr_t get_next_hash(Thread * Self, oop obj) {
    intptr_t value = 0;
    // hashCode 是个 jvm 参数，默认是 5
    if (hashCode == 0) {
        value = os::random();
    } else if (hashCode == 4) {
        value = cast_from_oop<intptr_t>(obj);
    } else {
        // Marsaglia's xor-shift scheme with thread-specific state
        // This is probably the best overall implementation -- we'll
        // likely make this the default in future releases.
        unsigned t = Self->_hashStateX;
        t ^= (t << 11);
        Self->_hashStateX = Self->_hashStateY;
        Self->_hashStateY = Self->_hashStateZ;
        Self->_hashStateZ = Self->_hashStateW;
        unsigned v = Self->_hashStateW;
        v = (v ^ (v >> 19)) ^ (t ^ (t >> 8));
        Self->_hashStateW = v;
        value = v;
    }
    value &= markOopDesc::hash_mask;
    return value;
}
```

```c++
class Thread: public ThreadShadow {
    jint _hashStateW;                           // Marsaglia Shift-XOR thread-local RNG
    jint _hashStateX;                           // thread-specific hashCode generator state
    jint _hashStateY;
    jint _hashStateZ;
};

Thread::Thread() {
    _hashStateX = os::random();
    _hashStateY = 842502087;
    _hashStateZ = 0x8767;    // (int)(3579807591LL & 0xffff) ;
    _hashStateW = 273326509;
}
```
