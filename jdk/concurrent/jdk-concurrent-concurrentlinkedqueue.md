# ConcurrentLinkedQueue

## 初始化

队列的首位是一个值

```java
public class ConcurrentLinkedQueue<E> extends AbstractQueue<E>
        implements Queue<E>, java.io.Serializable {
    transient volatile Node<E> head;
    private transient volatile Node<E> tail;

    public ConcurrentLinkedQueue() {
        head = tail = new Node<E>();
    }
}
```

## offer

```java
public class ConcurrentLinkedQueue<E> extends AbstractQueue<E>
        implements Queue<E>, java.io.Serializable {
    static final VarHandle NEXT;

    public boolean offer(E e) {
        final Node<E> newNode = new Node<E>(Objects.requireNonNull(e));
        Node<E> t = tail;
        // p = tail
        Node<E> p = t;
        for (; ; ) {
            // 初次 q = tail.next
            Node<E> q = p.next;
            if (q == null) {
                // cas 将 tail.next = newNode
                if (NEXT.compareAndSet(p, null, newNode)) {
                    // 执行成功，说明无竞争
                    if (p != t) {
                        // 至少第一次循环不会这样
                        TAIL.weakCompareAndSet(this, t, newNode);
                    }
                    return true;
                }
            } else if (p == q) {
                p = (t != (t = tail)) ? t : head;
            } else {
                // p ： tail
                // t :  tail
                // q : tail.next
                p = (p != t && t != (t = tail)) ? t : q;
                // p = tail.next
            }
        }
    }
}
```

第一个元素 offer 后的结果

- tail.next = nodeA

第二个元素 offer 后的结果

1. 第一次循环
    - q = nodeA
    - p = tail
    - t = tail
    - p = q = nodeA
2. 第二次循环
    - p = nodeA
    - q = p.next = nodeA.next
    - nodeA.next = nodeB
    - t = tail
    - p != t == true
    - tail = nodeB

```java
public class ConcurrentLinkedQueue<E> extends AbstractQueue<E>
        implements Queue<E>, java.io.Serializable {
    static final VarHandle NEXT;

    public boolean offer(E e) {
        final Node<E> newNode = new Node<E>(Objects.requireNonNull(e));
        Node<E> t = tail;
        // p = tail
        Node<E> p = t;
        for (; ; ) {
            // p = tail.next
            Node<E> q = p.next;
            // q = tail.next.next
            if (q == null) {
                // 进入这里
                // cas 将 tail.next.next = newNode
                if (NEXT.compareAndSet(p, null, newNode)) {
                    // 执行成功，说明无竞争
                    // p : tail.next
                    // t : tail
                    if (p != t) {
                        // 明显第二次这里会出现不一致
                        // cas 将 tail 的值设为 newNode
                        // 也就是出现新的尾
                        TAIL.weakCompareAndSet(this, t, newNode);
                    }
                    return true;
                }
            } else if (p == q) {
                p = (t != (t = tail)) ? t : head;
            } else {
                p = (p != t && t != (t = tail)) ? t : q;
            }
        }
    }
}
```

## poll

```java
public class ConcurrentLinkedQueue<E> extends AbstractQueue<E>
        implements Queue<E>, java.io.Serializable {
    public E poll() {
        restartFromHead:
        for (; ; ) {
            Node<E> h = head;
            Node<E> p = h;
            Node<E> q;
            for (; ; p = q) {
                // p: head
                final E item = p.item;
                if (item != null && p.casItem(item, null)) {
                    // head.item = null
                    // h: head
                    // p == h
                    if (p != h) {
                        // 至少第一次不会出现
                        updateHead(h, ((q = p.next) != null) ? q : p);
                    }
                    return item;
                } else if ((q = p.next) == null) {
                    // p: head
                    // q: head.next
                    // head.next == null
                    updateHead(h, p);
                    return null;
                } else if (p == q) {
                    // q: head.next 
                    // p: head
                    continue restartFromHead;
                }
            }
        }
    }

    final void updateHead(Node<E> h, Node<E> p) {
        // h: head
        // p: head
        if (h != p && HEAD.compareAndSet(this, h, p))
            NEXT.setRelease(h, h);
    }
}
```

第二次循环

```java
public class ConcurrentLinkedQueue<E> extends AbstractQueue<E>
        implements Queue<E>, java.io.Serializable {
    public E poll() {
        restartFromHead:
        for (; ; ) {
            Node<E> h = head;
            Node<E> p = h;
            Node<E> q;
            // P: head
            // q: head.next， 且 q != null
            for (; ; p = q) {
                // p: head.next
                final E item = p.item;
                if (item != null && p.casItem(item, null)) {
                    // head.next.item = null
                    // h: head
                    // p: head.next
                    if (p != h) {
                        // 进入了这里
                        // 第一个参数是 head
                        // q: head.next.next
                        // 如果 q != null，则 head = head.next.next
                        // 如果 q == null，则 head = head.next
                        updateHead(h, ((q = p.next) != null) ? q : p);
                    }
                    return item;
                } else if ((q = p.next) == null) {
                    // p: head
                    // q: head.next
                    // head.next == null
                    updateHead(h, p);
                    return null;
                } else if (p == q)
                    continue restartFromHead;
            }
        }
    }

    final void updateHead(Node<E> h, Node<E> p) {
        // h: head
        // p: head.next 或者 head.next.next
        if (h != p && HEAD.compareAndSet(this, h, p)) {
            NEXT.setRelease(h, h);
        }
    }
}
```
