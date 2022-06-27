# 基于Jdk11版本分析java的类热加载

## 启用类热加载

需要在 java 程序启动的命令行参数中添加 `-javaagent`，格式如下:

```shell
-javaagent:jarpath[options]=
```

jarpath 指向一个 jar 包，也称为 agent jar。