# netty new connection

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
        serverSocketChannel.accept();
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
//        int n = accept(this.fd, newfd, isaa);
        int n = accept0(this.fd, newfd, isaa);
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