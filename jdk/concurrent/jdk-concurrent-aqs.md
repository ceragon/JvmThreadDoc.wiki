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
        // - 尝试获取信号量，获取不到就会 park，之后等待被唤醒。
        // - 无论是什么原因被唤醒，都会重试获取信号量。
        // - 如果获取锁之前曾经被中断过，则进行
        if (!tryAcquire(arg) &&
                acquireQueued(addWaiter(Node.EXCLUSIVE), arg))
            selfInterrupt();
    }

    static void selfInterrupt() {
        Thread.currentThread().interrupt();
    }
}
```

### addWaiter

<details>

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

</details>

### acquireQueued

<details>

```java

public abstract class AbstractQueuedSynchronizer {
    final boolean acquireQueued(final Node node, int arg) {
        boolean interrupted = false;
        try {
            for (; ; ) {
                // 等同于 p = node.prev();
                final Node p = node.predecessor();
                if (p == head && tryAcquire(arg)) {
                    // 之所以这么判断，是因为 head 就是当前头节点。
                    // 如果自己前面就是头节点，那么就尝试获取 arg 个信号量
                    // 如果信号量获取成功，则完全可以将自己作为头节点。
                    setHead(node);
                    // 这里的意思是，p 是上一个拿到信号量的节点，node 是当前拿到信号量的节点。
                    // 只需要记录最后一个拿到信号量的节点即可。
                    p.next = null; // help GC
                    return interrupted;
                }
                // 走到这里有两种可能：
                // 1. 还没轮到自己获取信号量
                // 2. 信号量不够用
                if (shouldParkAfterFailedAcquire(p, node)) {
                    // 如果 p 的状态恰好是 SIGNAL 则执行
                    interrupted |= parkAndCheckInterrupt();
                }
                // 只要 prev 不是 SIGNAL 状态，都会重试
            }
        } catch (Throwable t) {
            cancelAcquire(node);
            if (interrupted)
                selfInterrupt();
            throw t;
        }
    }

    // 检查并更新未能获取的节点的状态。
    // 如果线程应该阻塞，则返回 true。
    // 这是所有采集循环中的主要信号控制。
    // 要求 pred == node.prev。
    private static boolean shouldParkAfterFailedAcquire(Node pred, Node node) {
        int ws = pred.waitStatus;
        if (ws == Node.SIGNAL) {
            // 说明前面的节点还在等待信号，还轮不到自己执行
            return true;
        }
        // CANCELLED =  1. 只有取消状态 > 0
        if (ws > 0) {
            // 说明 pred 应该要从等待队列移除
            do {
                // A -> B -> C。 B 是 pred， C 是node
                // 执行后， A -> C。 也就是把 B 移除了。
                node.prev = pred = pred.prev;
                // 现在的 pred 是 A。意思是看下 A 是否也需要移除
                // 另外，由于是循环链表，所以 pred 总有可能会指向 node，而node 的状态必然是 CANCELLED 状态
            } while (pred.waitStatus > 0);
            pred.next = node;
            // 既然前面有节点被移除了，可以再尝试一下是否能成功获取信号量
        } else {
            // 如果 pred 当前状态 <= 0，则尝试设为 SIGNAL 状态。
            pred.compareAndSetWaitStatus(ws, Node.SIGNAL);
            // 由于只尝试了一次 cas 操作，所以有可能设置不成功。所以也会重试一下
        }
        return false;
    }

    private final boolean parkAndCheckInterrupt() {
        // 阻塞线程
        LockSupport.park(this);
        // 被唤醒了。可能是被 release 唤醒，也可能是被 interrupt 唤醒
        return Thread.interrupted();
    }
}
```

</details>

### selfInterrupt

```java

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

```java

static final class Node {
    volatile int waitStatus;

    final Node predecessor() {
        Node p = prev;
        if (p == null)
            throw new NullPointerException();
        else
            return p;
    }

    final boolean compareAndSetWaitStatus(int expect, int update) {
        // 等同于 waitStatus.cas(expect, update);
        return WAITSTATUS.compareAndSet(this, expect, update);
    }
}
```

### LockSupport

#### park

```java
public class LockSupport {
    private static final Unsafe U = Unsafe.getUnsafe();
    private static final long PARKBLOCKER = U.objectFieldOffset(Thread.class, "parkBlocker");

    private static void setBlocker(Thread t, Object arg) {
        // 等价于 t.setParkBlocker(arg);
        // 由于 Thread 类的 parkBlocker 成员是 volatile 修饰的，然儿这里不想让编译器产生一个写屏障影响性能,所以就用了 unsafe 的方式调用。
        // volatile Object parkBlocker;
        U.putObject(t, PARKBLOCKER, arg);
    }

    // blocker 对应的是 AQS 对象本身。方法的作用是让当前线程休眠
    public static void park(Object blocker) {
        Thread t = Thread.currentThread();
        // == t.setParkBlocker(blocker); blocker 的主要作用是给 jfr 提供数据。
        setBlocker(t, blocker);
        // false 表示后面的时间不是绝对值，0L 表示不超时
        U.park(false, 0L);
        setBlocker(t, null);
    }
}
```

### Thread 方法

#### interrupted

```java
public
class Thread implements Runnable {
    public static boolean interrupted() {
        return currentThread().isInterrupted(true);
    }

    private native boolean isInterrupted(boolean ClearInterrupted);
}
```

#### interrupt

```java
public class Thread implements Runnable {
    private volatile Interruptible blocker;
    private final Object blockerLock = new Object();
    public void interrupt() {
        if (this != Thread.currentThread()) {
            checkAccess();
            synchronized (blockerLock) {
                // 目前看不出来在哪里赋值的
                Interruptible b = blocker;
                if (b != null) {
                    interrupt0();  // set interrupt status
                    b.interrupt(this);
                    return;
                }
            }
        }
        // 唤醒线程的一切 park() 状态
        interrupt0();
    }
    private native void interrupt0();
}
```