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
    private Node addWaiter(Node mode) {
        Node node = new Node(mode);
        for (; ; ) {
            // 尾节点
            Node oldTail = tail;
            if (oldTail != null) {
                // 说明有人在等待
                node.setPrevRelaxed(oldTail);
                if (compareAndSetTail(oldTail, node)) {
                    oldTail.next = node;
                    return node;
                }
            } else {
                initializeSyncQueue();
            }
        }
    }
}
```