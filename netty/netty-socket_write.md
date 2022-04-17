# netty socket write

## write 方法

```java
public abstract class AbstractChannel extends DefaultAttributeMap implements Channel {
    @Override
    public ChannelFuture write(Object msg) {
        return pipeline.write(msg);
    }
}
```

### tail context

```java
abstract class AbstractChannelHandlerContext implements ChannelHandlerContext, ResourceLeakHint {
    @Override
    public ChannelFuture write(final Object msg, final ChannelPromise promise) {
        write(msg, false, promise);
        return promise;
    }

    private void write(Object msg, boolean flush, ChannelPromise promise) {
        final AbstractChannelHandlerContext next = findContextOutbound(flush ?
                (MASK_WRITE | MASK_FLUSH) : MASK_WRITE);
        final Object m = pipeline.touch(msg, next);
        EventExecutor executor = next.executor();
        if (executor.inEventLoop()) {
        } else {
            final WriteTask task = WriteTask.newInstance(next, m, promise, flush);
            if (!safeExecute(executor, task, promise, m, !flush)) {
                task.cancel();
            }
        }
    }

    private static boolean safeExecute(EventExecutor executor, Runnable runnable,
                                       ChannelPromise promise, Object msg, boolean lazy) {
        if (lazy && executor instanceof AbstractEventExecutor) {
            ((AbstractEventExecutor) executor).lazyExecute(runnable);
        }
        return true;
    }
}
```

```java
public abstract class SingleThreadEventExecutor extends AbstractScheduledEventExecutor implements OrderedEventExecutor {
    // 默认是 false
    private final boolean addTaskWakesUp;

    @Override
    public void lazyExecute(Runnable task) {
        execute(ObjectUtil.checkNotNull(task, "task"), false);
    }

    private void execute(Runnable task, boolean immediate) {
        addTask(task);
        if (!inEventLoop) {
            startThread();
        }
        // lazy 的意思是不执行 wakeup
        if (!addTaskWakesUp && immediate) {
            wakeup(inEventLoop);
        }
    }
}
```

```java
static final class WriteTask implements Runnable {
    private static final ObjectPool<WriteTask> RECYCLER = ObjectPool.newPool(new ObjectCreator<WriteTask>() {
        @Override
        public WriteTask newObject(Handle<WriteTask> handle) {
            return new WriteTask(handle);
        }
    });

    static WriteTask newInstance(AbstractChannelHandlerContext ctx,
                                 Object msg, ChannelPromise promise, boolean flush) {
        WriteTask task = RECYCLER.get();
        init(task, ctx, msg, promise, flush);
        return task;
    }

    protected static void init(WriteTask task, AbstractChannelHandlerContext ctx,
                               Object msg, ChannelPromise promise, boolean flush) {
        task.ctx = ctx;
        task.msg = msg;
        task.promise = promise;
        if (ESTIMATE_TASK_SIZE_ON_SUBMIT) {
            task.size = ctx.pipeline.estimatorHandle().size(msg) + WRITE_TASK_OVERHEAD;
            ctx.pipeline.incrementPendingOutboundBytes(task.size);
        }
    }

    @Override
    public void run() {
        try {
            decrementPendingOutboundBytes();
            if (size >= 0) {
                ctx.invokeWrite(msg, promise);
            }
        } finally {
            recycle();
        }
    }
}
```

```java
abstract class AbstractChannelHandlerContext implements ChannelHandlerContext, ResourceLeakHint {
    void invokeWrite(Object msg, ChannelPromise promise) {
        if (invokeHandler()) {
            invokeWrite0(msg, promise);
        }
    }

    private void invokeWrite0(Object msg, ChannelPromise promise) {
        // 调用 head context 的 write 方法
        ((ChannelOutboundHandler) handler()).write(this, msg, promise);
    }
}
```

### head context

```java
final class HeadContext extends AbstractChannelHandlerContext
        implements ChannelOutboundHandler, ChannelInboundHandler {
    private final Unsafe unsafe;

    @Override
    public void write(ChannelHandlerContext ctx, Object msg, ChannelPromise promise) {
        unsafe.write(msg, promise);
    }
}
```

```java
protected abstract class AbstractUnsafe implements Unsafe {
    private volatile ChannelOutboundBuffer outboundBuffer = new ChannelOutboundBuffer(AbstractChannel.this);

    @Override
    public final void write(Object msg, ChannelPromise promise) {
        ChannelOutboundBuffer outboundBuffer = this.outboundBuffer;
        int size;
        msg = filterOutboundMessage(msg);
        size = pipeline.estimatorHandle().size(msg);
        if (size < 0) {
            size = 0;
        }
        outboundBuffer.addMessage(msg, size, promise);
    }
}
```

```java
public abstract class AbstractNioByteChannel extends AbstractNioChannel {
    @Override
    protected final Object filterOutboundMessage(Object msg) {
        if (msg instanceof ByteBuf) {
            ByteBuf buf = (ByteBuf) msg;
            if (buf.isDirect()) {
                return msg;
            }
            return newDirectBuffer(buf);
        }
        if (msg instanceof FileRegion) {
            return msg;
        }
        throw new UnsupportedOperationException(
                "unsupported message type: " + StringUtil.simpleClassName(msg) + EXPECTED_TYPES);
    }
}
```

## flush 方法

```java
public abstract class AbstractChannel extends DefaultAttributeMap implements Channel {
    @Override
    public Channel flush() {
        pipeline.flush();
        return this;
    }
}
```

```java
abstract class AbstractChannelHandlerContext implements ChannelHandlerContext, ResourceLeakHint {
    @Override
    public ChannelHandlerContext flush() {
        final AbstractChannelHandlerContext next = findContextOutbound(MASK_FLUSH);
        EventExecutor executor = next.executor();
        if (executor.inEventLoop()) {
        } else {
            Tasks tasks = next.invokeTasks;
            if (tasks == null) {
                next.invokeTasks = tasks = new Tasks(next);
            }
            safeExecute(executor, tasks.invokeFlushTask, channel().voidPromise(), null, false);
        }
    }

    private static boolean safeExecute(EventExecutor executor, Runnable runnable,
                                       ChannelPromise promise, Object msg, boolean lazy) {
        executor.execute(runnable);
        return true;
    }

    private static final class Tasks {
        private final Runnable invokeFlushTask = new Runnable() {
            @Override
            public void run() {
                next.invokeFlush();
            }
        };

        Tasks(AbstractChannelHandlerContext next) {
            this.next = next;
        }
    }
}
```

### head context

```java
final class HeadContext extends AbstractChannelHandlerContext
        implements ChannelOutboundHandler, ChannelInboundHandler {
    private final Unsafe unsafe;

    @Override
    public void flush(ChannelHandlerContext ctx) {
        unsafe.flush();
    }
}
```

```java

public abstract class AbstractChannel extends DefaultAttributeMap implements Channel {
    private volatile ChannelOutboundBuffer outboundBuffer = new ChannelOutboundBuffer(AbstractChannel.this);

    protected abstract class AbstractUnsafe implements Unsafe {
        @Override
        public final void flush() {
            ChannelOutboundBuffer outboundBuffer = this.outboundBuffer;
            outboundBuffer.addFlush();
            flush0();
        }

        protected void flush0() {
            if (inFlush0) {
                return;
            }
            final ChannelOutboundBuffer outboundBuffer = this.outboundBuffer;
            inFlush0 = true;
            doWrite(outboundBuffer);
            inFlush0 = false;
        }
    }
}
```

### doWrite 方法

```java
public abstract class AbstractNioByteChannel extends AbstractNioChannel {
    @Override
    protected void doWrite(ChannelOutboundBuffer in) throws Exception {
        int writeSpinCount = config().getWriteSpinCount();
        do {
            Object msg = in.current();
            if (msg == null) {
                clearOpWrite();
                return;
            }
            writeSpinCount -= doWriteInternal(in, msg);
        } while (writeSpinCount > 0);
        incompleteWrite(writeSpinCount < 0);
    }
}
```

```java
public abstract class AbstractNioByteChannel extends AbstractNioChannel {
    public static final int WRITE_STATUS_SNDBUF_FULL = Integer.MAX_VALUE;

    private int doWriteInternal(ChannelOutboundBuffer in, Object msg) throws Exception {
        if (msg instanceof ByteBuf) {
            ByteBuf buf = (ByteBuf) msg;
            if (!buf.isReadable()) {
                in.remove();
                return 0;
            }
            final int localFlushedAmount = doWriteBytes(buf);
            if (localFlushedAmount > 0) {
                in.progress(localFlushedAmount);
                if (!buf.isReadable()) {
                    in.remove();
                }
                return 1;
            }
        }
        return WRITE_STATUS_SNDBUF_FULL;
    }
}
```

```java

public class NioSocketChannel extends AbstractNioByteChannel implements io.netty.channel.socket.SocketChannel {
    @Override
    protected int doWriteBytes(ByteBuf buf) throws Exception {
        final int expectedWrittenBytes = buf.readableBytes();
        return buf.readBytes(javaChannel(), expectedWrittenBytes);
    }
}
```

```java
abstract class PooledByteBuf<T> extends AbstractReferenceCountedByteBuf {
    @Override
    public final int readBytes(GatheringByteChannel out, int length) throws IOException {
        int readBytes = out.write(_internalNioBuffer(readerIndex, length, false));
        readerIndex += readBytes;
        return readBytes;
    }
}
```

```java
class SocketChannelImpl extends SocketChannel implements SelChImpl {
    @Override
    public int write(ByteBuffer buf) throws IOException {
        writeLock.lock();
        beginWrite(blocking);
        n = IOUtil.write(fd, buf, -1, nd);
        endWrite(blocking, n > 0);
        writeLock.unlock();
        return IOStatus.normalize(n);
    }
}
```

```java
public class IOUtil {
    static int write(FileDescriptor fd, ByteBuffer src, long position,
                     NativeDispatcher nd)
            throws IOException {
        return write(fd, src, position, false, -1, nd);
    }

    static int write(FileDescriptor fd, ByteBuffer src, long position,
                     boolean directIO, int alignment, NativeDispatcher nd)
            throws IOException {
        if (src instanceof DirectBuffer) {
            return writeFromNativeBuffer(fd, src, position, directIO, alignment, nd);
        }
    }

    private static int writeFromNativeBuffer(FileDescriptor fd, ByteBuffer bb,
                                             long position, boolean directIO,
                                             int alignment, NativeDispatcher nd)
            throws IOException {
        int pos = bb.position();
        int rem = (pos <= lim ? lim - pos : 0);
        written = nd.write(fd, ((DirectBuffer) bb).address() + pos, rem);
    }
}
```

```java
class SocketDispatcher extends NativeDispatcher {
    int write(FileDescriptor fd, long address, int len) throws IOException {
        return FileDispatcherImpl.write0(fd, address, len);
    }
}
```

### jvm write0 实现

```c++
JNIEXPORT jint JNICALL
Java_sun_nio_ch_FileDispatcherImpl_write0(JNIEnv *env, jclass clazz,
                                          jobject fdo, jlong address, jint len) {
    jint fd = fdval(env, fdo);
    void *buf = (void *) jlong_to_ptr(address);
    return convertReturnVal(env, write(fd, buf, len), JNI_FALSE);
}
```

### linux write 实现

```c++
SYSCALL_DEFINE3(write, unsigned int, fd, const char __user *, buf,
		size_t, count) {
	struct file *file;
	ssize_t ret = -EBADF;
	int fput_needed;
	file = fget_light(fd, &fput_needed);
	if (file) {
		loff_t pos = file_pos_read(file);
		ret = vfs_write(file, buf, count, &pos);
		file_pos_write(file, pos);
		fput_light(file, fput_needed);
	}
	return ret;
}
```

## 关于 ChannelOutboundBuffer

```java
public final class ChannelOutboundBuffer {
    // 被刷新的链表结构中第一个条目
    private Entry flushedEntry;
    // 链表结构中第一个未刷新的条目
    private Entry unflushedEntry;
    // 表示缓冲区尾部的条目
    private Entry tailEntry;
    private int flushed;

    // write 的时候添加一个新的 msg
    public void addMessage(Object msg, int size, ChannelPromise promise) {
        Entry entry = Entry.newInstance(msg, size, total(msg), promise);
        if (tailEntry == null) {
            // 像是一种保护措施，因为 removeEntry() 中移除最后一个条目时，会把 flushedEntry 置为 null
            flushedEntry = null;
        } else {
            // 将自己放到链表的尾部
            Entry tail = tailEntry;
            tail.next = entry;
        }
        // 自己成为尾部
        tailEntry = entry;
        if (unflushedEntry == null) {
            // 自己作为未刷新的条目第一位
            unflushedEntry = entry;
        }
        // 增加缓存区的大小
        incrementPendingOutboundBytes(entry.pendingSize, false);
    }

    private void incrementPendingOutboundBytes(long size, boolean invokeLater) {
        if (size == 0) {
            return;
        }
        long newWriteBufferSize = TOTAL_PENDING_SIZE_UPDATER.addAndGet(this, size);
        if (newWriteBufferSize > channel.config().getWriteBufferHighWaterMark()) {
            // 超过高水位限制会设为不可写
            setUnwritable(invokeLater);
        }
    }
    private void decrementPendingOutboundBytes(long size, boolean invokeLater, boolean notifyWritability) {
        if (size == 0) {
            return;
        }
        long newWriteBufferSize = TOTAL_PENDING_SIZE_UPDATER.addAndGet(this, -size);
        if (notifyWritability && newWriteBufferSize < channel.config().getWriteBufferLowWaterMark()) {
            // 只要低于低水位就会设置为可写状态
            setWritable(invokeLater);
        }
    }

    // flush 时会调用
    // 主要作用就是记录需要刷新的条目
    public void addFlush() {
        Entry entry = unflushedEntry;
        if (entry != null) {
            if (flushedEntry == null) {
                // 设置一个正在等待刷新的条目
                flushedEntry = entry;
            }
            do {
                // 已刷新条目增加
                flushed++;
                // entry = unflushedEntry 的定义是第一个未刷新的条目
                // entry.next 就是下一个未刷新的条目
                entry = entry.next;
            } while (entry != null);
            // 此时 entry == null，且不存在未刷新的条目
            unflushedEntry = null;
        }
    }

    // 第一个等待写出的条目
    public Object current() {
        Entry entry = flushedEntry;
        if (entry == null) {
            return null;
        }
        return entry.msg;
    }
    // 由于一个条目中的数据可能无法一次性写出完毕，所以需要记录写出了多少
    public void progress(long amount) {
        // 第一个等待被写出的条目
        Entry e = flushedEntry;
        // 条目当前的已发去数量
        long progress = e.progress + amount;
        // 记录已发出数量
        e.progress = progress;
    }

    // 用于删除第一个等待刷新的条目，仅当条目被 read 完成的时候调用
    public boolean remove() {
        // 第一个等待被写出的条目
        Entry e = flushedEntry;
        Object msg = e.msg;
        // pendingSize 就是这个消息包的实际大小
        int size = e.pendingSize;
        removeEntry(e);
        if (!e.cancelled) {
            // only release message, notify and decrement if it was not canceled before.
            ReferenceCountUtil.safeRelease(msg);
            safeSuccess(promise);
            decrementPendingOutboundBytes(size, false, true);
        }
        // recycle the entry
        e.recycle();
        return true;
    }
    // 这个 removeEntry 方法只能被上面的 remove 调用
    private void removeEntry(Entry e) {
        // 条目 -1
        if (--flushed == 0) {
            // 说明待刷新的包都已经刷新完毕
            flushedEntry = null;
            if (e == tailEntry) {
                // 移除最后一个条目，需要把 tailEntry 记为 null
                tailEntry = null;
                // 都移除最后一个条目了，那么未刷新的条目肯定是空
                unflushedEntry = null;
            }
        } else {
            // 还有待刷新的条目，遍历下一个待刷新的条目
            flushedEntry = e.next;
        }
    }
}
```