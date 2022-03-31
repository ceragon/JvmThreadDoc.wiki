# Jdk 中的 AbstractQueuedSynchronizer

## 结构体

```java
public abstract class AbstractQueuedSynchronizer extends AbstractOwnableSynchronizer
        implements java.io.Serializable {
    private transient volatile Node head;
    private transient volatile Node tail;
    private volatile int state;
}
```

```java
static final class Node {
    static final Node SHARED = new Node();
    static final Node EXCLUSIVE = null;
    static final int CANCELLED = 1;
    static final int SIGNAL = -1;
    static final int CONDITION = -2;
    static final int PROPAGATE = -3;
    volatile int waitStatus;
    volatile Node prev;
    volatile Node next;
    volatile Thread thread;
    Node nextWaiter;
}
```

## acquire

```java
public abstract class AbstractQueuedSynchronizer {
    public final void acquire(int arg) {
        // - 尝试请求 arg 个信号量
        // - 添加到等待队列
        if (!tryAcquire(arg) &&
                acquireQueued(addWaiter(Node.EXCLUSIVE), arg))
            selfInterrupt();
    }
}
```

### addWaiter

```java

public abstract class AbstractQueuedSynchronizer {
    // 该方法保证一定可以将自己放到队尾
    private Node addWaiter(Node mode) {
        Node node = new Node(mode);
        for (; ; ) {
            // 尾节点
            Node oldTail = tail;
            if (oldTail != null) {
                // 说明有人在等待
                // 等同于 node.setPrev(oldTail)，之所以不直接set，因为 prev 变量是 volatile
                // 此时也不急切的要保证可见性，ps: 换成 AtomicReference 就自带 lazySet 方法了
                node.setPrevRelaxed(oldTail);
                // cas 地将自己放到 tail 后面
                if (compareAndSetTail(oldTail, node)) {
                    // 既然自己成了 tail，就把自己加到 旧的 tail 后面
                    oldTail.next = node;
                    return node;
                }
            } else {
                // 初始化
                initializeSyncQueue();
            }
        }
    }

    /**
     * 所谓的初始化，就是将自己同时作为 head 和 tail
     */
    private final void initializeSyncQueue() {
        Node h;
        if (HEAD.compareAndSet(this, null, (h = new Node())))
            tail = h;
    }
}
```

### acquireQueued

```java

public abstract class AbstractQueuedSynchronizer {
    final boolean acquireQueued(final Node node, int arg) {
        boolean interrupted = false;
        try {
            for (; ; ) {
                // 等同于 p = node.prev();
                final Node p = node.predecessor();
                if (p == head && tryAcquire(arg)) {
                    // 之所以这么判断，是因为 head 就是当前最活跃的节点。
                    // 如果自己前面就是最活跃的节点，那么就尝试获取 arg 个信号量
                    // 如果信号量获取成功，则完全可以将自己作为最活跃的节点。
                    setHead(node);
                    p.next = null; // help GC
                    return interrupted;
                }
                if (shouldParkAfterFailedAcquire(p, node))
                    interrupted |= parkAndCheckInterrupt();
            }
        } catch (Throwable t) {
            cancelAcquire(node);
            if (interrupted)
                selfInterrupt();
            throw t;
        }
    }
}
```

## 通用方法

### compareAndSetTail

```java

public abstract class AbstractQueuedSynchronizer {
    private final boolean compareAndSetTail(Node expect, Node update) {
        // 等同于 oldTail = tail;
        //       if tail == expect; 
        //          tail = update; 
        //       return oldTail;
        return TAIL.compareAndSet(this, expect, update);
    }
}
```

### node 方法

#### 

```java

static final class Node {
    final Node predecessor() {
        Node p = prev;
        if (p == null)
            throw new NullPointerException();
        else
            return p;
    }
}
```