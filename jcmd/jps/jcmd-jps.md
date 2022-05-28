# jps

## 显示样例

```bash
$ jps -l
65416 jdk.jcmd/sun.tools.jps.Jps
```

## 显示的源码

位于 openJdk 的 jdk.jcmd 包中

```java
package sun.tools.jps;

public class Jps {
    private static Arguments arguments;

    public static void main(String[] args) {
        // 组装参数
        arguments = new Arguments(args);
        HostIdentifier hostId = arguments.hostId();
        MonitoredHost monitoredHost = MonitoredHost.getMonitoredHost(hostId);
        Set<Integer> jvms = monitoredHost.activeVms();
        for (Integer jvm : jvms) {
            StringBuilder output = new StringBuilder();
            int lvmid = jvm;
            output.append(String.valueOf(lvmid));
            if (arguments.isQuiet()) {
                System.out.println(output);
                continue;
            }
            output.append(' ').append(MonitoredVmUtil.mainClass(vm,
                    arguments.showLongPaths()));
        }
    }
}
```

### 参数初始化

```java
public class Arguments {
    private boolean help;
    private boolean quiet;
    private boolean longPaths;
    private boolean vmArgs;
    private boolean vmFlags;
    private boolean mainArgs;
    private String hostname;
    private HostIdentifier hostId;

    public Arguments(String[] args) throws IllegalArgumentException {
        int argc = 0;
        for (argc = 0; (argc < args.length) && (args[argc].startsWith("-"));
             argc++) {
            String arg = args[argc];
            // -q 的意思就是 只输出进程ID
            if (arg.compareTo("-q") == 0) {
                quiet = true;
            } else if (arg.startsWith("-")) {
                for (int j = 1; j < arg.length(); j++) {
                    switch (arg.charAt(j)) {
                        case 'm':
                            mainArgs = true;
                            break;
                        case 'l':
                            longPaths = true;
                            break;
                        case 'v':
                        case 'V':
                            vmFlags = true;
                            break;
                    }
                }
            }
        }
        switch (args.length - argc) {
            case 0:
                // hostname 会当做 //localhost
                hostname = null;
                break;
            case 1:
                // 最后一个参数会当做 hostname, 格式为 //
                hostname = args[args.length - 1];
                break;
        }
        hostId = new HostIdentifier(hostname);
    }
}
```

### MonitoredHost 与 activeVms

```java
public abstract class MonitoredHost {
    private static ServiceLoader<MonitoredHostService> monitoredHostServiceLoader =
            ServiceLoader.load(MonitoredHostService.class, MonitoredHostService.class.getClassLoader());

    public static MonitoredHost getMonitoredHost(HostIdentifier hostId) throws MonitorException {
        for (MonitoredHostService mhs : monitoredHostServiceLoader) {
            if (mhs.getScheme().equals(hostId.getScheme())) {
                mh = mhs.getMonitoredHost(hostId);
            }
        }
    }
}
```

```java
public final class MonitoredHostLocalService implements MonitoredHostService {
    @Override
    public MonitoredHost getMonitoredHost(HostIdentifier hostId) throws MonitorException {
        return new MonitoredHostProvider(hostId);
    }
}
```

```java
public class MonitoredHostProvider extends MonitoredHost {
    private LocalVmManager vmManager;

    public MonitoredHostProvider(HostIdentifier hostId) {
        this.vmManager = new LocalVmManager();
    }

    public Set<Integer> activeVms() {
        return vmManager.activeVms();
    }
}
```

```java
public class LocalVmManager {
    private List<String> tmpdirs;
    public LocalVmManager() {
        this(null);
    }
    public LocalVmManager(String user) {
        this.userName = user;
        if (userName == null) {
            tmpdirs = PerfDataFile.getTempDirectories(null, 0);
        }
    }
    public synchronized Set<Integer> activeVms() {
        Set<Integer> jvmSet = new HashSet<>();
        for (String dir : tmpdirs) {
            
        }
    }
}
```

```java
public class PerfDataFile {
    private static final PlatformSupport platSupport = PlatformSupport.getInstance();
    public static List<String> getTempDirectories(String userName, int vmid) {
        List<String> list = platSupport.getTemporaryDirectories(vmid);
        if (userName == null) {
            return list;
        }
    }
}
```

```java
public class PlatformSupport {
    private static final String tmpDirName;
    static {
        String tmpdir = VMSupport.getVMTemporaryDirectory();
        tmpDirName = tmpdir;
    }
    public List<String> getTemporaryDirectories(int vmid) {
        return List.of(tmpDirName);
    }
}
```

```java

```