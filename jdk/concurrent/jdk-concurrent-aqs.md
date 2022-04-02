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

    private void setHead(Node node) {
        head = node;
        node.thread = null;
        node.prev = null;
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

## release

```java
public abstract class AbstractQueuedSynchronizer extends AbstractOwnableSynchronizer
        implements java.io.Serializable {
    public final boolean release(int arg) {
        if (tryRelease(arg)) {
            Node h = head;
            // 友情提醒：head 可能是 release 的调用者。。。。。
            //  - head 是本人：既然 head 是本人，那么 head 的 next 就是下一个等待获取信号量的线程
            //  - head 是他人：所以下面的判断主要就是判断他人的状态。
            // 节点的 waitStatus 不为0，说明节点可能处于 SIGNAL(-1) 状态，也就是等待唤醒。或者 CANCELED(1)
            if (h != null && h.waitStatus != 0) {
                unparkSuccessor(h);
            }
            // 如果 h 已经获取到了信号量，就不管了。反正 h 早晚也会释放信号量
            return true;
        }
        return false;
    }
}
```

### unparkSuccessor

```java
public abstract class AbstractQueuedSynchronizer extends AbstractOwnableSynchronizer
        implements java.io.Serializable {
    private void unparkSuccessor(Node node) {
        // 期望 node 的状态是 SIGNAL(-1)
        int ws = node.waitStatus;
        // 探讨 node 是谁的问题：
        //  - 是本人：那么 waitStatus 不出意外是 0。 
        //  - 是他人：之所以本人会从 head 的位置离开，只可能是他人正常获取到了信号量。
        //          这里 < 0 的判定目前感觉是一种修正策略
        if (ws < 0) {
            // ws 可能处于 SIGNAL(-1) 状态
            // 尝试 cas 将 ws 变为0
            node.compareAndSetWaitStatus(ws, 0);
        }
        // 这里继续探讨 node 是谁的问题
        //  - 是本人：既然是本人，唤醒 next 也就是下一个等待者无可厚非。
        //  - 是他人：上面解释过了，他人必然也拿到信号量了，所以没有必要唤醒 node，所以更加应该唤醒 node.next
        // 后续节点
        Node s = node.next;
        // CANCELED(1) s 可能被 cancel 了。
        // 准备唤醒下一个等待者，结果这个人不存在，或者状态是 CANCELED(1)
        if (s == null || s.waitStatus > 0) {
            // help gc
            s = null;
            // 逐步分析, p 是尾部
            // p != node && p != null 这可以转化成 p != null && p != node
            // p 如果等于空，就表示队列是空的，因为 p 是队尾。
            // p 如果等于 node，而 node 是 head，也就是判断一下队列是否只有 p 这一个节点
            // p 的 waitStatus <= 0，说明这个节点的状态正常
            // p = p.prev ： p 是队尾，p.prev 是队尾的前一个节点。
            // 翻译一下：就是从队尾开始往前遍历，找一个最靠前的状态正常的节点，然后将其唤醒
            for (Node p = tail; p != node && p != null; p = p.prev)
                if (p.waitStatus <= 0)
                    s = p;
        }
        if (s != null)
            LockSupport.unpark(s.thread);
    }
}
```

## acquire & release 总结

### 情况一

count = 1，A 请求 1 信号量, B 请求 1 信号量

| state       | count | head | tail | queue                       | 备注                      |
|-------------|-------|------|------|-----------------------------|-------------------------|
| init        | 1     | null | null |                             |                         |
| A acquire 1 | 0     | null | null |                             |                         |
| B acquire 1 | 0     | B    | B    | B(S)<->B(S)                 |                         |
| B  park     | 0     | B    | B    | B(S)<->B(S)                 |                         |
| A release 1 | 1     | B    | B    | B(S)<->B(S)                 |                         |
| A unpark B  | 1     | B    | B    | B(0)<->B(0)                 | B 的 next 还是 B，所以 A 唤醒 B |
| B acquire 1 | 0     | B    | B    | B(0)<- B(0) ; B(0)-> null   |                         |
| B release 1 | 1     | B    | B    | B(0)<- B(0) ; B(0)-> null   |                         |

## acquireShared

```java

public abstract class AbstractQueuedSynchronizer {
    public final void acquireShared(int arg) {
        if (tryAcquireShared(arg) < 0) {
            // 信号量不足
            doAcquireShared(arg);
        }
        // 获取成功
    }

    private void doAcquireShared(int arg) {
        // SHARED = new Node();
        // node.nextWaiter = Node.SHARED;
        final Node node = addWaiter(Node.SHARED);
        boolean interrupted = false;
        try {
            for (; ; ) {
                // 上一个节点
                final Node p = node.predecessor();
                // 上一个节点就是头节点
                if (p == head) {
                    // r 是扣除 arg 后剩余信号量
                    int r = tryAcquireShared(arg);
                    if (r >= 0) {
                        // 信号量获取成功
                        setHeadAndPropagate(node, r);
                        p.next = null; // help GC
                        return;
                    }
                }
                if (shouldParkAfterFailedAcquire(p, node))
                    interrupted |= parkAndCheckInterrupt();
            }
        } catch (Throwable t) {
            cancelAcquire(node);
            throw t;
        } finally {
            if (interrupted)
                selfInterrupt();
        }
    }
}
```

### setHeadAndPropagate

<details>

```java
public abstract class AbstractQueuedSynchronizer {
    // ci此方法是获取信号量成功后调用，
    private void setHeadAndPropagate(Node node, int propagate) {
        Node h = head;
        // 按照惯例，获取信号量成功后将自己作为头节点
        setHead(node);

        if (propagate > 0 ||  // 还有未使用的信号量
                h == null ||  // 没有可用信号量，但是头节点也不存在
                h.waitStatus < 0 ||  // 没有可用信号量，头结点也不为空，但是头节点在等待信号量
                (h = head) == null || h.waitStatus < 0) { // 没有可用信号量，头结点也不为空，头结点已获取信号量或被取消
            // 一言以蔽之，self 都能运行，那么 等待 SIGNAL 的 head 也许也能运行。
            Node s = node.next;
            if (s == null || s.isShared()) {
                // 如果 node 后面没有节点了，或者是共享节点，就尝试唤醒一下
                // 为啥是本次唤醒？因为也许 head 能获取到信号量，
                // 甚至有可能让 next 获取到信号量
                doReleaseShared();
            }
        }
    }
}
```

</details>

## releaseShared

```java
public abstract class AbstractQueuedSynchronizer {
    public final boolean releaseShared(int arg) {
        if (tryReleaseShared(arg)) {
            // 信号量释放成功
            doReleaseShared();
            return true;
        }
        return false;
    }

    private void doReleaseShared() {
        for (; ; ) {
            Node h = head;
            if (h != null && h != tail) {
                // 只要队列中不止一个元素就进来
                int ws = h.waitStatus;
                // head 有两种情况：
                //  - 是自身：由于自身已经拿到信号量，且已经释放了，状态只能是 0
                //  - 是他人：通常只有当获取到信号量后，才能把自己放到 head 位
                if (ws == Node.SIGNAL) {
                    // A -> B，A 获得了信号量，B 等待获取。
                    // 此时 B 就是 Head，且 B 的 waitStatus 就是 SIGNAL
                    if (!h.compareAndSetWaitStatus(Node.SIGNAL, 0)) {
                        // 没能把 head 的状态改回来
                        continue;            // loop to recheck cases
                    }
                    // 如果此时没有 C 出现，那么由于 B Next 为空，所以唤醒的是B
                    // 假设 C 出现了，确实会把 C 唤醒。但是早晚也会把 B 唤醒
                    unparkSuccessor(h);
                } else if (ws == 0 &&
                        !h.compareAndSetWaitStatus(0, Node.PROPAGATE)) {
                    // head 已经拿到信号量了，设为 PROPAGATE 是为了跳过头节点的检查
                    continue;                // loop on failed CAS
                }
            }
            if (h == head)                   // loop if head changed
                break;
        }
    }
}
```

## acquireShared & releaseShared



## 通用方法

<details>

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

</details>
