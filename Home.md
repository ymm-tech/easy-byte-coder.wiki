[TOC]



# 使用指南

## 环境要求

1. JDK[6,11]
2. Linux／UNIX／MacOS / Windows 

## 本地安装

1. 下载最新稳定版本 

2. 修改copyfile.sh中的目录地址

3. 执行命令

   ```
   mvn clean install
   sh copyfile.sh
   ```

## 启动注入

Attach(动态注入)模式时,此工具依赖被注入应用的jvm运行时的环境变量，请确认JAVA_HOME是否存在，Agent(静态注入)模式无需此配置

attach模式启动:

```
java -Xbootclasspath/a:$JAVA_HOME/lib/tools.jar -jar bootstrap.jar
```

选择注入进程：

![image-20200818201959949](./img/image-20200818201959949.png)