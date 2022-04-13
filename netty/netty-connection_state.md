# netty connection 状态

## 监听新的连接

```java
public final class NioEventLoop extends SingleThreadEventLoop {
    private void processSelectedKey(SelectionKey k, AbstractNioChannel ch) {
        final AbstractNioChannel.NioUnsafe unsafe = ch.unsafe();
        int readyOps = k.readyOps();
        if ((readyOps & (SelectionKey.OP_READ | SelectionKey.OP_ACCEPT)) != 0 || readyOps == 0) {
            unsafe.read();
        }
    }
}
```

### java 的 accept 方法

```java
private final class NioMessageUnsafe extends AbstractNioUnsafe {
    private final List<Object> readBuf = new ArrayList<Object>();

    @Override
    public void read() {
        int localRead = doReadMessages(readBuf);
        // 这里的 ChannelRead 是作用于 ServerChannel(监听的channel) 的 handler
        pipeline.fireChannelRead(readBuf.get(0));
    }

    @Override
    protected int doReadMessages(List<Object> buf) throws Exception {
        SocketChannel ch = SocketUtils.accept(javaChannel());
        buf.add(new NioSocketChannel(this, ch));
    }
}
```

```java
public final class SocketUtils {
    public static SocketChannel accept(final ServerSocketChannel serverSocketChannel) throws IOException {
        return serverSocketChannel.accept();
    }
}
```

```java
class ServerSocketChannelImpl extends ServerSocketChannel implements SelChImpl {
    private final ReentrantLock acceptLock = new ReentrantLock();

    @Override
    public SocketChannel accept() throws IOException {
        acceptLock.lock();
        FileDescriptor newfd = new FileDescriptor();
        InetSocketAddress[] isaa = new InetSocketAddress[1];
//        int n = accept(this.fd, newfd, isaa);
        int n = accept0(this.fd, newfd, isaa);
        InetSocketAddress isa = isaa[0];
        SocketChannel sc = new SocketChannelImpl(provider(), newfd, isa);
        acceptLock.unlock();
        return sc;
    }
}
```

### jvm 的 accept 方法

```c++
JNIEXPORT jint JNICALL
Java_sun_nio_ch_ServerSocketChannelImpl_accept0(JNIEnv *env, jobject this,
                                                jobject ssfdo, jobject newfdo,
                                                jobjectArray isaa)
{
    jint ssfd = (*env)->GetIntField(env, ssfdo, fd_fdID);
    SOCKETADDRESS sa;
    socklen_t sa_len = sizeof(SOCKETADDRESS);
    newfd = accept(ssfd, &sa.sa, &sa_len);
    (*env)->SetIntField(env, newfdo, fd_fdID, newfd);
    remote_ia = NET_SockaddrToInetAddress(env, &sa, (int *)&remote_port);
    isa = (*env)->NewObject(env, isa_class, isa_ctorID, remote_ia, remote_port);
    (*env)->SetObjectArrayElement(env, isaa, 0, isa);
    return 1;
}
```

### glibc 的 accept 方法

```c
int
__libc_accept (int fd, __SOCKADDR_ARG addr, socklen_t *len)
{
    return SYSCALL_CANCEL (accept, fd, addr.__sockaddr__, len);
}
```

### linux 内核的 accept 方法

```c
SYSCALL_DEFINE3(accept, int, fd, struct sockaddr __user *, upeer_sockaddr,
		int __user *, upeer_addrlen)
{
	return sys_accept4(fd, upeer_sockaddr, upeer_addrlen, 0);
}
```

```c
SYSCALL_DEFINE4(accept4, int, fd, struct sockaddr __user *, upeer_sockaddr,
		int __user *, upeer_addrlen, int, flags)
{
    struct socket *sock, *newsock;
    struct file *newfile;
    int err, newfd, fput_needed;
    
    sock = sockfd_lookup_light(fd, &err, &fput_needed);
    newsock = sock_alloc();
    newsock->type = sock->type;
    newsock->ops = sock->ops;
    newfd = sock_alloc_file(newsock, &newfile, flags);
    err = security_socket_accept(sock, newsock);
    fput(newfile);
    put_unused_fd(newfd);
    fput_light(sock->file, fput_needed);
    return err;
}
```

## ServerChannel 的 channelRead

```java
public class DefaultChannelPipeline implements ChannelPipeline {
    final AbstractChannelHandlerContext head;
    final AbstractChannelHandlerContext tail;

    protected DefaultChannelPipeline(Channel channel) {
        // 由此可知，head 和 tail 就是两个空实现
        tail = new TailContext(this);
        head = new HeadContext(this);
        head.next = tail;
        tail.prev = head;
    }

    @Override
    public final ChannelPipeline fireChannelRead(Object msg) {
        // pipeline 是管道的意思，这里是 fireChannelRead 这个管道的起始
        // 这里的 msg 是 SocketChannel
        AbstractChannelHandlerContext.invokeChannelRead(head, msg);
        return this;
    }
}
```

### ServerChannel 的 pipeline 中 head 的 ChannelRead

```java
abstract class AbstractChannelHandlerContext implements ChannelHandlerContext, ResourceLeakHint {
    static void invokeChannelRead(final AbstractChannelHandlerContext next, Object msg) {
        // 当前的 next 实际上是 head
        // 这里返回的是 ServerChannel 绑定的 EventLoop
        EventExecutor executor = next.executor();
        if (executor.inEventLoop()) { // 这个 executor 是不是当前线程，默认是
            // 如果为 ServerChannel 添加了一个自定义 Handler，那么这里的 next 就是那个 Handler。
            // 例如本例中的 LoggingHandler 
            next.invokeChannelRead(m);
        }
    }

    private void invokeChannelRead(Object msg) {
        // 当前还在 head 对象的方法体内
        if (invokeHandler()) {
            // head 是个 AbstractChannelHandlerContext，它关联了一个唯一的 handler。
            // 而且 head 的 handler 就是自身
            ((ChannelInboundHandler) handler()).channelRead(this, msg);
        }
    }
}
```

```java
final class HeadContext extends AbstractChannelHandlerContext
        implements ChannelOutboundHandler, ChannelInboundHandler {
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        // 当前执行的是 head 的 channelRead
        // head 只是简单的转发到下一个 context
        ctx.fireChannelRead(msg);
    }
}
```

### ServerChannel 的 pipeline 中 head 执行下一个 context

```java
abstract class AbstractChannelHandlerContext implements ChannelHandlerContext, ResourceLeakHint {
    @Override
    public ChannelHandlerContext fireChannelRead(final Object msg) {
        // 当前仍然处于 head 对象中
        // findContextInbound 会查到下一个 context 是 LoggingHandler 
        invokeChannelRead(findContextInbound(MASK_CHANNEL_READ), msg);
        return this;
    }

    private AbstractChannelHandlerContext findContextInbound(int mask) {
        AbstractChannelHandlerContext ctx = this;
        // currentExecutor 当前仍然是 serverChannel 对应的 executor
        EventExecutor currentExecutor = executor();
        do {
            // pipeline 中的下一个 context
            ctx = ctx.next;
            // 校验一下这个 context 是否满足 mask 的要求
        } while (skipContext(ctx, currentExecutor, mask, MASK_ONLY_INBOUND));
        // 查到了合适的 context
        return ctx;
    }

    static void invokeChannelRead(final AbstractChannelHandlerContext next, Object msg) {
        // next 对应的是 LoggingHandler
        EventExecutor executor = next.executor();
        // executor 仍然是 serverChannel 绑定的 eventLoop
        if (executor.inEventLoop()) {
            // 执行 LoggingHandler 的 read 
            next.invokeChannelRead(m);
        }
    }

    private void invokeChannelRead(Object msg) {
        // 当前已经处于 LoggingHandler 的 context 中
        if (invokeHandler()) {
            // handler() 返回的就是 LoggingHandler
            ((ChannelInboundHandler) handler()).channelRead(this, msg);
        }
    }
}
```

### ServerChannel 的 pipeline 中 Logging Context 执行 channelRead

```java
public class LoggingHandler extends ChannelDuplexHandler {
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
        if (logger.isEnabled(internalLevel)) {
            logger.log(internalLevel, format(ctx, "READ", msg));
        }
        // 转到 pipeline 的下一个 context
        ctx.fireChannelRead(msg);
    }
}
```

### ServerChannel 的 pipeline 中 Logging Context 转发到下一个 context

```java
abstract class AbstractChannelHandlerContext implements ChannelHandlerContext, ResourceLeakHint {
    @Override
    public ChannelHandlerContext fireChannelRead(final Object msg) {
        // findContextInbound 此时会找到 ServerBootstrapAcceptor，这是 pipeline 的最后一环
        invokeChannelRead(findContextInbound(MASK_CHANNEL_READ), msg);
        return this;
    }

    static void invokeChannelRead(final AbstractChannelHandlerContext next, Object msg) {
        // next 对应的是 ServerBootstrapAcceptor
        EventExecutor executor = next.executor();
        // executor 还是 serverChannel 的 eventLoop
        if (executor.inEventLoop()) {
            next.invokeChannelRead(m);
        }
    }

    private void invokeChannelRead(Object msg) {
        // 此时已经处于 ServerBootstrapAcceptor 的方法中
        if (invokeHandler()) {
            // handler() 对应的就是 ServerBootstrapAcceptor 
            ((ChannelInboundHandler) handler()).channelRead(this, msg);
        }
    }

}
```

### ServerChannel 的 pipeline 中 ServerBootstrap Context 执行 channelRead

```java
private static class ServerBootstrapAcceptor extends ChannelInboundHandlerAdapter {
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        final Channel child = (Channel) msg;
        // 把 socketChannel 的 pipeline 置入 childHandler
        child.pipeline().addLast(childHandler);
        // 设置属性
        setChannelOptions(child, childOptions, logger);
        setAttributes(child, childAttrs);
        // 将 channel 注册到一个 worker 的 EventLoop
        childGroup.register(child);
    }
}
```

### 注册一个 SocketChannel

```java
public abstract class MultithreadEventLoopGroup extends MultithreadEventExecutorGroup implements EventLoopGroup {
    @Override
    public ChannelFuture register(Channel channel) {
        // 通过 next() 选择一个 eventLoop
        return next().register(channel);
    }
}
```

### 选择一个 eventLoop，并与 SocketChannel 绑定

```java
public abstract class SingleThreadEventLoop extends SingleThreadEventExecutor implements EventLoop {
    @Override
    public ChannelFuture register(Channel channel) {
        // 将 channel 注册到选中的 eventLoop 中
        return register(new DefaultChannelPromise(channel, this));
    }

    @Override
    public ChannelFuture register(final ChannelPromise promise) {
        promise.channel().unsafe().register(this, promise);
        return promise;
    }
}
```

### 执行 SocketChannel 注册，并执行后续处理

```java
public abstract class AbstractChannel extends DefaultAttributeMap implements Channel {
    protected abstract class AbstractUnsafe implements Unsafe {
        private boolean neverRegistered = true;

        @Override
        public final void register(EventLoop eventLoop, final ChannelPromise promise) {
            AbstractChannel.this.eventLoop = eventLoop;
            if (eventLoop.inEventLoop()) {
            } else {
                eventLoop.execute(new Runnable() {
                    @Override
                    public void run() {
                        register0(promise);
                    }
                });
            }
        }

        private void register0(ChannelPromise promise) {
            boolean firstRegistration = neverRegistered;
            doRegister();
            neverRegistered = false;
            pipeline.invokeHandlerAddedIfNeeded();
            // 以下是 channel 完整的生命周期
            // channelRegistered -> channelActive -> channelInactive -> channelUnregistered
            pipeline.fireChannelRegistered();
            if (isActive()) {
                if (firstRegistration) {
                    // channelActive 最终执行的是当前 channel 的 handler 中的 channelActive
                    pipeline.fireChannelActive();
                }
            }
        }
    }
}
```

```java
public abstract class AbstractNioChannel extends AbstractChannel {
    volatile SelectionKey selectionKey;

    @Override
    protected void doRegister() throws Exception {
        // javaChannel() 对应的是刚刚建立连接的 channel。eventLoop() 就是选择的 eventLoop
        // 所以这里的意思就是把 channel 注册到 eventLoop 对应的 selector 上，并返回注册信息
        selectionKey = javaChannel().register(eventLoop().unwrappedSelector(), 0, this);
    }
}
```

### 执行 SocketChannel 的 handlerAdded

```java
public class DefaultChannelPipeline implements ChannelPipeline {
    private boolean firstRegistration = true;
    private boolean registered;

    final void invokeHandlerAddedIfNeeded() {
        if (firstRegistration) {
            firstRegistration = false;
            callHandlerAddedForAllHandlers();
        }
    }

    private void callHandlerAddedForAllHandlers() {
        final PendingHandlerCallback pendingHandlerCallbackHead;
        synchronized (this) {
            registered = true;
            pendingHandlerCallbackHead = this.pendingHandlerCallbackHead;
            this.pendingHandlerCallbackHead = null;
        }
        PendingHandlerCallback task = pendingHandlerCallbackHead;
        while (task != null) {
            task.execute();
            task = task.next;
        }
    }
}
```

```java
public class DefaultChannelPipeline implements ChannelPipeline {
    private final class PendingHandlerAddedTask extends PendingHandlerCallback {
        @Override
        void execute() {
            EventExecutor executor = ctx.executor();
            if (executor.inEventLoop()) {
                callHandlerAdded0(ctx);
            }
        }
    }

    private void callHandlerAdded0(final AbstractChannelHandlerContext ctx) {
        ctx.callHandlerAdded();
    }
}

```

```java
abstract class AbstractChannelHandlerContext implements ChannelHandlerContext, ResourceLeakHint {
    final void callHandlerAdded() throws Exception {
        if (setAddComplete()) {
            handler().handlerAdded(this);
        }
    }
}
```

### 执行 SocketChannel 的 initChannel 逻辑

```java

@Sharable
public abstract class ChannelInitializer<C extends Channel> extends ChannelInboundHandlerAdapter {
    @Override
    public void handlerAdded(ChannelHandlerContext ctx) throws Exception {
        if (ctx.channel().isRegistered()) {
            if (initChannel(ctx)) {
            }
        }
    }

    private boolean initChannel(ChannelHandlerContext ctx) throws Exception {
        if (initMap.add(ctx)) {
            initChannel((C) ctx.channel());
        }
    }
}
```

```java
public final class EchoServer {
    public static void main(String[] args) throws Exception {
        final EchoServerHandler serverHandler = new EchoServerHandler();
        ServerBootstrap b = new ServerBootstrap();
        b.group(bossGroup, workerGroup)
                .childHandler(new ChannelInitializer<SocketChannel>() {
                    @Override
                    public void initChannel(SocketChannel ch) throws Exception {
                        ChannelPipeline p = ch.pipeline();
                        if (sslCtx != null) {
                            p.addLast(sslCtx.newHandler(ch.alloc()));
                        }
                        p.addLast(new LoggingHandler(LogLevel.INFO));
                        p.addLast(serverHandler);
                    }
                });
    }
}
```

## 连接被动关闭

```java
public final class NioEventLoop extends SingleThreadEventLoop {
    private void processSelectedKey(SelectionKey k, AbstractNioChannel ch) {
        final AbstractNioChannel.NioUnsafe unsafe = ch.unsafe();
        int readyOps = k.readyOps();
        if ((readyOps & (SelectionKey.OP_READ | SelectionKey.OP_ACCEPT)) != 0 || readyOps == 0) {
            unsafe.read();
        }
    }
}
```

```java
protected class NioByteUnsafe extends AbstractNioUnsafe {
    @Override
    public final void read() {
        final ChannelPipeline pipeline = pipeline();
        ByteBuf byteBuf = null;
        boolean close = false;
        try {
            byteBuf = allocHandle.allocate(allocator);
            allocHandle.lastBytesRead(doReadBytes(byteBuf));
            if (allocHandle.lastBytesRead() <= 0) {
                close = allocHandle.lastBytesRead() < 0;
            }
            if (close) {
                // 正常被动关闭
                closeOnRead(pipeline);
            }
        } catch (Throwable t) {
            // 异常被动关闭
            handleReadException(pipeline, byteBuf, t, close, allocHandle);
        }
    }
}
```

```java
public class NioSocketChannel extends AbstractNioByteChannel implements io.netty.channel.socket.SocketChannel {
    @Override
    protected int doReadBytes(ByteBuf byteBuf) throws Exception {
        final RecvByteBufAllocator.Handle allocHandle = unsafe().recvBufAllocHandle();
        allocHandle.attemptedBytesRead(byteBuf.writableBytes());
        return byteBuf.writeBytes(javaChannel(), allocHandle.attemptedBytesRead());
    }
}
```

```java
public abstract class AbstractByteBuf extends ByteBuf {
    int writerIndex;

    @Override
    public int writeBytes(ScatteringByteChannel in, int length) throws IOException {
        int writtenBytes = setBytes(writerIndex, in, length);
        if (writtenBytes > 0) {
            writerIndex += writtenBytes;
        }
        return writtenBytes;
    }
}
```

```java
abstract class PooledByteBuf<T> extends AbstractReferenceCountedByteBuf {
    @Override
    public final int setBytes(int index, ScatteringByteChannel in, int length) throws IOException {
        return in.read(internalNioBuffer(index, length));
    }
}
```

```java
class SocketChannelImpl extends SocketChannel implements SelChImpl {
    private final ReentrantLock readLock = new ReentrantLock();

    @Override
    public int read(ByteBuffer buf) throws IOException {
        int n = 0;
        readLock.lock();
        n = IOUtil.read(fd, buf, -1, nd);
        readLock.unlock();
        return IOStatus.normalize(n);
    }
}
```

```java
public class IOUtil {
    static int read(FileDescriptor fd, ByteBuffer dst, long position,
                    NativeDispatcher nd) throws IOException {
        return read(fd, dst, position, false, -1, nd);
    }

    static int read(FileDescriptor fd, ByteBuffer dst, long position,
                    boolean directIO, int alignment, NativeDispatcher nd) throws IOException {
        if (dst instanceof DirectBuffer)
            return readIntoNativeBuffer(fd, dst, position, directIO, alignment, nd);
    }

    private static int readIntoNativeBuffer(FileDescriptor fd, ByteBuffer bb,
                                            long position, boolean directIO,
                                            int alignment, NativeDispatcher nd) throws IOException {
        int pos = bb.position();
        int lim = bb.limit();
        int rem = (pos <= lim ? lim - pos : 0);
        if (position != -1) {
        } else {
            n = nd.read(fd, ((DirectBuffer) bb).address() + pos, rem);
        }
        return n;
    }
}
```

```java
class SocketDispatcher extends NativeDispatcher {
    int read(FileDescriptor fd, long address, int len) throws IOException {
        return FileDispatcherImpl.read0(fd, address, len);
    }
}
```

### Jvm read0 实现

```c++
JNIEXPORT jint JNICALL
Java_sun_nio_ch_FileDispatcherImpl_read0(JNIEnv *env, jclass clazz,
                             jobject fdo, jlong address, jint len) {
    jint fd = fdval(env, fdo);
    void *buf = (void *)jlong_to_ptr(address);
    return convertReturnVal(env, read(fd, buf, len), JNI_TRUE);
}
```

### Glibc read 实现

