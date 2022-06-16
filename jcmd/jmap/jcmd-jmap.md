# jmap

## 显示样例

```shell
$ jhsdb jmap --heap --pid 31556

JVM version is 11.0.4+11-LTS

using thread-local object allocation.
Garbage-First (G1) GC with 13 thread(s)

Heap Configuration:
   MinHeapFreeRatio         = 40
   MaxHeapFreeRatio         = 70
   MaxHeapSize              = 2147483648 (2048.0MB)
   NewSize                  = 1363144 (1.2999954223632812MB)
   MaxNewSize               = 1287651328 (1228.0MB)
   OldSize                  = 5452592 (5.1999969482421875MB)
   NewRatio                 = 2
   SurvivorRatio            = 8
   MetaspaceSize            = 21807104 (20.796875MB)
   CompressedClassSpaceSize = 528482304 (504.0MB)
   MaxMetaspaceSize         = 536870912 (512.0MB)
   G1HeapRegionSize         = 4194304 (4.0MB)

Heap Usage:
G1 Heap:
   regions  = 512
   capacity = 2147483648 (2048.0MB)
   used     = 645041952 (615.1599426269531MB)
   free     = 1502441696 (1432.8400573730469MB)
   30.037106573581696% used
G1 Young Generation:
Eden Space:
   regions  = 4
   capacity = 29360128 (28.0MB)
   used     = 16777216 (16.0MB)
   free     = 12582912 (12.0MB)
   57.142857142857146% used
Survivor Space:
   regions  = 1
   capacity = 4194304 (4.0MB)
   used     = 4194304 (4.0MB)
   free     = 0 (0.0MB)
   100.0% used
G1 Old Generation:
   regions  = 150
   capacity = 629145600 (600.0MB)
   used     = 624070432 (595.1599426269531MB)
   free     = 5075168 (4.840057373046875MB)
   99.19332377115886% used
```

```shell
$ ./jhsdb jmap --histo --pid 15532

JVM version is 11.0.4+11-LTS
Iterating over heap. This may take a while...
Object Histogram:

num       #instances    #bytes  Class description
--------------------------------------------------------------------------
1:              50053   9540128 byte[]
2:              9645    3826408 char[]
3:              14071   1163648 int[]
4:              18019   915568  java.lang.Object[]
5:              19258   462192  java.lang.String
6:              3854    456280  java.lang.Class
7:              6481    311088  java.util.HashMap
8:              8605    275360  java.util.concurrent.ConcurrentHashMap$Node
9:              2975    238000  sun.rmi.transport.ConnectionInputStream
10:             5950    238000  java.io.ObjectOutputStream$HandleTable
11:             2975    214200  sun.rmi.transport.ConnectionOutputStream
12:             13243   211888  java.lang.Object
13:             6010    192320  java.rmi.server.UID
14:             5624    179968  java.util.HashMap$Node
```

## 显示源码

```java
public class SALauncher {
}
```