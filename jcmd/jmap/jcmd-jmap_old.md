# jmap old

## 显示样例

```shell
$ jmap -histo:live pid
  num     #instances         #bytes  class name (module)
-------------------------------------------------------
   1:        350965      612819840  [B (java.base@11.0.4)
   2:         75791       21757000  [Ljava.lang.Object; (java.base@11.0.4)
   3:        658665       21077280  java.util.HashMap$Node (java.base@11.0.4)
   4:        384262       18444576  java.util.HashMap (java.base@11.0.4)
   5:        175259       16354736  [Ljava.util.HashMap$Node; (java.base@11.0.4)
   6:         84084       15047344  [I (java.base@11.0.4)
   7:        131072       11534336  io.netty.buffer.PooledUnsafeDirectByteBuf
   8:        287688        9206016  io.netty.util.Recycler$DefaultHandle
```

## 显示源码

```java
public class JMap {
    public static void main(String[] args) throws Exception {
        
    }
}
```