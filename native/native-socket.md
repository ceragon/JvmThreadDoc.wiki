# Jvm 中的 Socket

## server 监听

一段标准的 java 启动 server socket 监听的方法

```java
public class SocketServer {
    private static final int PORT = 80;
    public static void main(String[] args) throws IOException {
        ServerSocket serverSocket = new ServerSocket(PORT);
        Socket server = serverSocket.accept();
        DataInputStream in = new DataInputStream(server.getInputStream());
        System.out.println(in.readUTF());
        DataOutputStream out = new DataOutputStream(server.getOutputStream());
        out.writeUTF("谢谢连接我：" + server.getLocalSocketAddress() + "\nGoodbye!");
        server.close();
    }
}
```

socket 创建方法

```java
public class ServerSocket implements java.io.Closeable {
    SocketImpl getImpl() throws SocketException {
        if (!created)
            createImpl();
        return impl;
    }
    void createImpl() throws SocketException {
        impl.create(true);
        created = true;
    }
}
```

监听的方法

```java
public class ServerSocket implements java.io.Closeable {
    public void bind(SocketAddress endpoint, int backlog) throws IOException {
        getImpl().bind(epoint.getAddress(), epoint.getPort());
        getImpl().listen(backlog); 
    }
}
```

### socket 创建

#### java 实现

```java
public final class NioSocketImpl extends SocketImpl implements PlatformSocketImpl {
    protected void create(boolean stream) throws IOException {
        FileDescriptor fd;
        if (server) {
            fd = Net.serverSocket(true);
        }
        this.fd = fd;
    }
}        
```

```java
public class Net {
    static FileDescriptor serverSocket(boolean stream) {
        return serverSocket(UNSPEC, stream);
    }
    static FileDescriptor serverSocket(ProtocolFamily family, boolean stream) {
        boolean preferIPv6 = isIPv6Available() &&
            (family != StandardProtocolFamily.INET);
        return IOUtil.newFD(socket0(preferIPv6, stream, true, fastLoopback));
    }
    private static native int socket0(boolean preferIPv6, boolean stream, boolean reuse, boolean fastLoopback);
}
```

#### native 实现

```c++
JNIEXPORT jint JNICALL
Java_sun_nio_ch_Net_socket0(JNIEnv *env, jclass cl, jboolean preferIPv6,
                            jboolean stream, jboolean reuse, jboolean ignored) {
    int fd;
    int type = (stream ? SOCK_STREAM : SOCK_DGRAM);
    int domain = (ipv6_available() && preferIPv6) ? AF_INET6 : AF_INET;
    // unix 标准的 socket 接口，用于生成 socket 的文件描述符
    fd = socket(domain, type, 0);
    if (fd < 0) {
        return handleSocketError(env, errno);
    }
    if (reuse) {
        int arg = 1;
        // unix 标准的 socket 接口，用于修改 socket 的配置
        if (setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, (char*)&arg, sizeof(arg)) < 0) {
            close(fd);
            return -1;
        }
    }
    return fd;
}
```

### bind 方法

#### java 实现

```java
public final class NioSocketImpl extends SocketImpl implements PlatformSocketImpl {
    protected void bind(InetAddress host, int port) throws IOException {
        Net.bind(fd, host, port);
    }
}

```

```java
public class Net {
    public static void bind(FileDescriptor fd, InetAddress addr, int port) throws IOException {
        bind(UNSPEC, fd, addr, port);
    }
    static void bind(ProtocolFamily family, FileDescriptor fd, InetAddress addr, int port) throws IOException {
        bind0(fd, preferIPv6, exclusiveBind, addr, port);
    }
    private static native void bind0(FileDescriptor fd, boolean preferIPv6, boolean useExclBind, InetAddress addr, int port) throws IOException;
}
```

#### native 实现

```c++
JNIEXPORT void JNICALL
Java_sun_nio_ch_Net_bind0(JNIEnv *env, jclass clazz, jobject fdo, jboolean preferIPv6,
                          jboolean useExclBind, jobject iao, int port){
    SOCKETADDRESS sa;
    int sa_len = 0;
    int rv = 0;
    if (NET_InetAddressToSockaddr(env, iao, port, &sa, &sa_len, preferIPv6) != 0) {
        return;
    }
    rv = NET_Bind(fdval(env, fdo), &sa, sa_len);
    if (rv != 0) {
        handleSocketError(env, errno);
    }
}
```

```c++
int
NET_Bind(int fd, SOCKETADDRESS *sa, int len)
{
    int rv;
    int arg, alen;
    // unix 标准的 socket 接口，用于告诉内核程序将指定监听端口与 fd 关联起来
    rv = bind(fd, &sa->sa, len);
    return rv;
}
```

### listen 方法

#### java 实现

```java
public final class NioSocketImpl extends SocketImpl implements PlatformSocketImpl {
    protected void listen(int backlog) throws IOException {
            Net.listen(fd, backlog < 1 ? 50 : backlog);
        }
    }
}
```

```java
public class Net {
    static native void listen(FileDescriptor fd, int backlog) throws IOException;
}
```

#### native 实现

```c++
JNIEXPORT void JNICALL
Java_sun_nio_ch_Net_listen(JNIEnv *env, jclass cl, jobject fdo, jint backlog) {
    // unix 标准的 socket 接口，用于启动监听 
    listen(fdval(env, fdo), backlog);
}
```

### accept 函数

#### java 实现

```java
public class ServerSocket implements java.io.Closeable {
    public Socket accept() throws IOException {
        Socket s = new Socket((SocketImpl) null);
        implAccept(s);
        return s;
    }
    
    protected final void implAccept(Socket s) throws IOException {
        SocketImpl si = s.impl;
        if (si == null) {
            si = implAccept();
            s.setImpl(si);
            s.postAccept();
            return;
        }
    }
    
    private SocketImpl implAccept() throws IOException {
        if (impl instanceof PlatformSocketImpl) {
            return platformImplAccept();
        } 
    }
    private SocketImpl platformImplAccept() throws IOException {
        SocketImpl psi = SocketImpl.createPlatformSocketImpl(false);
        implAccept(psi);
        return psi;
    }
    private void implAccept(SocketImpl si) throws IOException {
        impl.accept(si); 
    }
}
```

```java
public final class NioSocketImpl extends SocketImpl implements PlatformSocketImpl {
    protected void accept(SocketImpl si) throws IOException {
        FileDescriptor newfd = new FileDescriptor();
        int n = 0; 
        n = Net.accept(fd, newfd, isaa);
        InetSocketAddress localAddress;
        localAddress = Net.localAddress(newfd);
        IOUtil.configureBlocking(newfd, true);
    }
}
```

```java
public class Net {
    public static native int accept(FileDescriptor fd,
                                    FileDescriptor newfd,
                                    InetSocketAddress[] isaa) throws IOException;
}
```

#### native 实现

```c++
JNIEXPORT jint JNICALL
Java_sun_nio_ch_Net_accept(JNIEnv *env, jclass clazz, jobject fdo, jobject newfdo, jobjectArray isaa) {
    jint fd = fdval(env, fdo);
    jint newfd;
    SOCKETADDRESS sa;
    socklen_t sa_len = sizeof(SOCKETADDRESS);
    jobject remote_ia;
    jint remote_port = 0;
    jobject isa;
    for (;;) {
        // unix 标准的 socket 接口。用于接收一个新的连接
        newfd = accept(fd, &sa.sa, &sa_len);
        if (newfd >= 0) {
            break;
        }
        if (errno != ECONNABORTED) {
            break;
        }
    }
    setfdval(env, newfdo, newfd);
    remote_ia = NET_SockaddrToInetAddress(env, &sa, (int *)&remote_port);
    isa = (*env)->NewObject(env, isa_class, isa_ctorID, remote_ia, remote_port);
    (*env)->SetObjectArrayElement(env, isaa, 0, isa);
    return 1;
}
```

### connect 函数

#### java 实现

```java
public class Socket implements java.io.Closeable {
    public void connect(SocketAddress endpoint, int timeout) throws IOException {
        InetSocketAddress epoint = (InetSocketAddress) endpoint;
        InetAddress addr = epoint.getAddress ();
        int port = epoint.getPort();
        if (!created)
            createImpl(true);
        if (!oldImpl)
            impl.connect(epoint, timeout);
        else if (timeout == 0) {
            if (epoint.isUnresolved())
                impl.connect(addr.getHostName(), port);
            else
                impl.connect(addr, port);
        } else
            throw new UnsupportedOperationException("SocketImpl.connect(addr, timeout)");
        connected = true;
    }
}
```

```java
class SocksSocketImpl extends PlainSocketImpl implements SocksConsts {
    protected void connect(SocketAddress endpoint, int timeout) throws IOException {
        delegate.connect(epoint, remainingMillis(deadlineMillis));
    }
}
```

```java
public final class NioSocketImpl extends SocketImpl implements PlatformSocketImpl {
    int n = Net.connect(fd, address, port);
}
```

```java
public class Net {
    static int connect(FileDescriptor fd, InetAddress remote, int remotePort) throws IOException {
        return connect(UNSPEC, fd, remote, remotePort);
    }
    static int connect(ProtocolFamily family, FileDescriptor fd, InetAddress remote, int remotePort) throws IOException {
        return connect0(preferIPv6, fd, remote, remotePort);
    }
    private static native int connect0(boolean preferIPv6,
                                       FileDescriptor fd,
                                       InetAddress remote,
                                       int remotePort) throws IOException;
}
```

#### native 实现

```c++
Java_sun_nio_ch_Net_connect0(JNIEnv *env, jclass clazz, jboolean preferIPv6,
                             jobject fdo, jobject iao, jint port) {
    SOCKETADDRESS sa;
    int sa_len = 0;
    int rv;
    // unix 标准的接口，用于主动发起和服务端的连接
    rv = connect(fdval(env, fdo), &sa.sa, sa_len);
    return 1;
}
```

## IO 多路复用 - poll

### 修改 pollfd 列表

#### java 实现

```java
class PollSelectorImpl extends SelectorImpl {
    private void putDescriptor(int i, int fd) {
        int offset = SIZE_POLLFD * i + FD_OFFSET;
        pollArray.putInt(offset, fd);
    }    
    private void putEventOps(int i, int event) {
        int offset = SIZE_POLLFD * i + EVENT_OFFSET;
        pollArray.putShort(offset, (short)event);
    }
    
    private void add(SelectionKeyImpl ski, int ops) {
        expandIfNeeded();
        int index = pollArraySize;
        putDescriptor(index, ski.getFDVal());
        putEventOps(index, ops);
        putReventOps(index, 0);
        ski.setIndex(index);
        pollArraySize++;
        pollKeys.add(ski);
    }
    
    private void processUpdateQueue() {
        SelectionKeyImpl ski;
        while ((ski = updateKeys.pollFirst()) != null) {
            int newEvents = ski.translateInterestOps();
            if (ski.isValid()) {
                int index = ski.getIndex();
                if (index > 0) {
                    if (newEvents == 0) {
                        remove(ski);
                    } else {
                        update(ski, newEvents);
                    }
                } else if (newEvents != 0) {
                    add(ski, newEvents);
                }
            }
        }
    }
    public void setEventOps(SelectionKeyImpl ski) {
        updateKeys.addLast(ski);
    }
}
```

```java
public final class SelectionKeyImpl extends AbstractSelectionKey {
    public SelectionKey interestOps(int ops) {
        int oldOps = (int) INTERESTOPS.getAndSet(this, ops);
        if (ops != oldOps) {
            selector.setEventOps(this);
        }
        return this;
    }
}
```

### 调用 poll

#### java 实现

```java
public abstract class SelectorImpl extends AbstractSelector {
    @Override
    public final int select(long timeout) throws IOException {
        if (timeout < 0)
            throw new IllegalArgumentException("Negative timeout");
        return lockAndDoSelect(null, (timeout == 0) ? -1 : timeout);
    }    
    private int lockAndDoSelect(Consumer<SelectionKey> action, long timeout) throws IOException {
        return doSelect(action, timeout);
    }
    
}
```

```java
class PollSelectorImpl extends SelectorImpl {
    @Override
    protected int doSelect(Consumer<SelectionKey> action, long timeout) throws IOException {
        int numPolled;
        do {
            long startTime = timedPoll ? System.nanoTime() : 0;
            numPolled = poll(pollArray.address(), pollArraySize, to);
        } while (numPolled == IOStatus.INTERRUPTED);
        return processEvents(action);
    }
    private static native int poll(long pollAddress, int numfds, int timeout);
}
```

#### native 实现

```c++
JNIEXPORT jint JNICALL
Java_sun_nio_ch_PollSelectorImpl_poll(JNIEnv *env, jclass clazz,
                                      jlong address, jint numfds,
                                      jint timeout) {
    struct pollfd *a;
    int res;
    a = (struct pollfd *) jlong_to_ptr(address);
    res = poll(a, numfds, timeout);
    return (jint) res;
}
```

## IO 多路复用 - epoll

java 原生不支持 epoll，以下使用 Netty 的 epoll 实现进行列举

### epoll 初始化

#### java 实现

```java
class EpollEventLoop extends SingleThreadEventLoop {
    EpollEventLoop(EventLoopGroup parent, Executor executor, int maxEvents,
                   SelectStrategy strategy, RejectedExecutionHandler rejectedExecutionHandler,
                   EventLoopTaskQueueFactory taskQueueFactory, EventLoopTaskQueueFactory tailTaskQueueFactory) {
        FileDescriptor epollFd = null;
        FileDescriptor eventFd = null;
        FileDescriptor timerFd = null;
        this.epollFd = epollFd = Native.newEpollCreate();
        this.eventFd = eventFd = Native.newEventFd();
        this.timerFd = timerFd = Native.newTimerFd();
        Native.epollCtlAdd(epollFd.intValue(), timerFd.intValue(), Native.EPOLLIN | Native.EPOLLET);
    }
}
```

### epoll_create

#### java 实现

```java
public final class Native {
    public static FileDescriptor newEpollCreate() {
        return new FileDescriptor(epollCreate());
    }
    private static native int epollCreate();
}
```

#### native 实现

```c++
static jint netty_epoll_native_epollCreate(JNIEnv* env, jclass clazz) {
    jint efd = epoll_create(126);
    return efd;
}
```

### epoll_ctl

#### java 实现

```java
class EpollEventLoop extends SingleThreadEventLoop {
    void add(AbstractEpollChannel ch) throws IOException {
        int fd = ch.socket.intValue();
        Native.epollCtlAdd(epollFd.intValue(), fd, ch.flags);
    }
}
```

```java
public final class Native {
    public static void epollCtlAdd(int efd, final int fd, final int flags) throws IOException {
        int res = epollCtlAdd0(efd, fd, flags);
    }
    private static native int epollCtlAdd0(int efd, int fd, int flags);
}
```

#### native 实现

```c++
static jint netty_epoll_native_epollCtlAdd0(JNIEnv* env, jclass clazz, jint efd, jint fd, jint flags) {
    // 操作添加一个监听，
    int res = epollCtl(env, efd, EPOLL_CTL_ADD, fd, flags);
    if (res < 0) {
        return -errno;
    }
    return res;
}
static inline jint epollCtl(JNIEnv* env, jint efd, int op, jint fd, jint flags) {
    uint32_t events = flags;
    struct epoll_event ev = {
        .data.fd = fd,
        .events = events
    };
    // linux 的 epoll 接口，用于修改某个 fd 的监听类型
    return epoll_ctl(efd, op, fd, &ev);
}
```

events 支持的类型如下：

- EPOLLIN：表示对应的文件描述字可以读；
- EPOLLOUT：表示对应的文件描述字可以写；
- EPOLLRDHUP：表示套接字的一端已经关闭，或者半关闭；
- EPOLLHUP：表示对应的文件描述字被挂起；
- EPOLLET：设置为 edge-triggered，默认为 level-triggered。

### epoll_wait

#### java 实现

```java
class EpollEventLoop extends SingleThreadEventLoop {
    private int epollWaitNoTimerChange() throws IOException {
        return Native.epollWait(epollFd, events, false);
    }
}
```

```java
public final class Native {
    static int epollWait(FileDescriptor epollFd, EpollEventArray events, boolean immediatePoll) throws IOException {
        return epollWait(epollFd, events, immediatePoll ? 0 : -1);
    }
    static int epollWait(FileDescriptor epollFd, EpollEventArray events, int timeoutMillis) throws IOException {
        int ready = epollWait(epollFd.intValue(), events.memoryAddress(), events.length(), timeoutMillis);
        return ready;
    }
    private static native int epollWait(int efd, long address, int len, int timeout);
}
```

#### native 实现

```c++
static jint netty_epoll_native_epollWait(JNIEnv* env, jclass clazz, jint efd, jlong address, jint len, jint timeout) {
    struct epoll_event *ev = (struct epoll_event*) (intptr_t) address;
    int result, err;
    do {
        // linux 的标准接口，用于监听 epoll 的返回结果
        result = epoll_wait(efd, ev, len, timeout);
        if (result >= 0) {
            return result;
        }
    } while((err = errno) == EINTR);
    return -err;
}
```

## read

### java 实现

```java
class SocketChannelImpl extends SocketChannel implements SelChImpl {
    public int read(ByteBuffer buf) throws IOException {
        n = IOUtil.read(fd, buf, -1, nd); 
    }
}
```


```java
public class IOUtil {
    static int read(FileDescriptor fd, ByteBuffer dst, long position, NativeDispatcher nd) throws IOException {
        return read(fd, dst, position, false, false, -1, nd);
    }
    static int read(FileDescriptor fd, ByteBuffer dst, long position, boolean directIO, boolean async, int alignment, NativeDispatcher nd) throws IOException {
        ByteBuffer bb;
        int rem = dst.remaining();
        if (directIO) {
            Util.checkRemainingBufferSizeAligned(rem, alignment);
            bb = Util.getTemporaryAlignedDirectBuffer(rem, alignment);
        } else {
            bb = Util.getTemporaryDirectBuffer(rem);
        }
        try {
            int n = readIntoNativeBuffer(fd, bb, position, directIO, async, alignment, nd);
            bb.flip();
            if (n > 0)
                dst.put(bb);
            return n;
        } finally {
            Util.offerFirstTemporaryDirectBuffer(bb);
        }
    }
    private static int readIntoNativeBuffer(FileDescriptor fd, ByteBuffer bb,
                                            long position, boolean directIO,
                                            boolean async, int alignment,
                                            NativeDispatcher nd) throws IOException {
        n = nd.read(fd, bufferAddress(bb) + pos, rem);
    }
}
```

```java
class SocketDispatcher extends NativeDispatcher {
    int read(FileDescriptor fd, long address, int len) throws IOException {
        return read0(fd, address, len);
    }
    private static native int read0(FileDescriptor fd, long address, int len) throws IOException;
}
```

### native 实现

```c++
JNIEXPORT jint JNICALL
 Java_sun_nio_ch_SocketDispatcher_read0(JNIEnv *env, jclass clazz,
                                        jobject fdo, jlong address, jint len) {
    jint fd = fdval(env, fdo);
    void *buf = (void *)jlong_to_ptr(address);
    // unix 的标准接口，用于读取从文件中读取数据到 buf 中
    jint n = read(fd, buf, len);
    if ((n == -1) && (errno == ECONNRESET || errno == EPIPE)) {
        JNU_ThrowByName(env, "sun/net/ConnectionResetException", "Connection reset");
        return IOS_THROWN;
    } else {
        return convertReturnVal(env, n, JNI_TRUE);
    }
}


```

## write

### java 实现

```java
class SocketChannelImpl extends SocketChannel implements SelChImpl {
    public int write(ByteBuffer buf) throws IOException {
        n = IOUtil.write(fd, buf, -1, nd);
    }
}
```

```java
public class IOUtil {
    static int write(FileDescriptor fd, ByteBuffer src, long position, NativeDispatcher nd) throws IOException {
        return write(fd, src, position, false, false, -1, nd);
    }
    static int write(FileDescriptor fd, ByteBuffer src, long position,
                     boolean directIO, boolean async, int alignment,
                     NativeDispatcher nd) throws IOException {
        return writeFromNativeBuffer(fd, src, position, directIO, async, alignment, nd);
    }
    private static int writeFromNativeBuffer(FileDescriptor fd, ByteBuffer bb,
                                             long position, boolean directIO,
                                             boolean async, int alignment,
                                             NativeDispatcher nd) throws IOException {
        written = nd.write(fd, bufferAddress(bb) + pos, rem);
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

```java
class FileDispatcherImpl extends FileDispatcher {
    static native int write0(FileDescriptor fd, long address, int len) throws IOException;
}
```

### native 实现

```c++
JNIEXPORT jint JNICALL
Java_sun_nio_ch_FileDispatcherImpl_write0(JNIEnv *env, jclass clazz,
                              jobject fdo, jlong address, jint len) {
    jint fd = fdval(env, fdo);
    void *buf = (void *)jlong_to_ptr(address);
    // write 是 unix 标准接口，用于写 buf 到指定文件
    return convertReturnVal(env, write(fd, buf, len), JNI_FALSE);
}
```

## close

