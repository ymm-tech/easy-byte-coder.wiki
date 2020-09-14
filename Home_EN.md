# Developer Guide

## Environment requirement

1. JDK[6,11]
2. Linux／UNIX／MacOS / Windows

## Install locally

1. download source code which is a recent stable release.

2. modify the directory address of `copyfile.sh`

3. execute the commands: 

   ```
   mvn clean install
   sh copyfile.sh
   ```

## Injection

In Attach mode (dynamic injection), Easy-byte-coder depends on the jvm runtime environment variable, please make sure **JAVA_HOME** existed. Agent mode has no need for this setting.

Start in Attach mode:

```
java -Xbootclasspath/a:$JAVA_HOME/lib/tools.jar -jar bootstrap.jar
```

 Next, select the process to inject:

![image-20200818201959949](https://github.com/ymm-tech/easy-byte-coder/raw/master/img/image-20200818201959949.png)

If injection successes, you should see something like:

```
Attaching to target JVM with PID: 91420
Attached to target JVM and loaded Java agent successfully
```

If you need to modify JDK source codes, like injecting JDK methods, or making many modifications when starting, you can use Agent mode.

Start in Agent mode:

```
-javaagent:/Users/xujie/work/ymm/jar/agent.jar=plugins=systemtime.jar
```

## Project structure

```
├── zodiac-client
│   ├── agent 	agent main class, premain mothod 
│   ├── client-bootstrap  agent bootstrap,parameter parsing classLoader initialization,attach main class
│   ├── plugins	 for plugins，write codes about custom aop
│   ├── runtime-common-api 	runtime library, include ZodiacResource
│   └── traffic-handler	core codes for executing byte-code injection
└── zodiac-common  pom file
```

## plugins development guideline

[plugins development guideline](./plugins%20development%20guideline.md)

## plugins annotation

[plugins annotation](./plugins%20annotation.md)

## Use cases

- [attach mode injection case: real-time repair a Null-Pointer-Exception](https://github.com/ymm-tech/easy-byte-coder/wiki/%E5%8A%A8%E6%80%81%E6%B3%A8%E5%85%A5%E6%A1%88%E4%BE%8B%EF%BC%9A%E5%AE%9E%E6%97%B6%E4%BF%AE%E5%A4%8D%E4%B8%80%E4%B8%AA%E7%A9%BA%E6%8C%87%E9%92%88%E5%BC%82%E5%B8%B8)
- [agent mode injection case: Inject a Spring Bean to Implement parameters and return values interception of Service method, based on Spring Around](https://github.com/ymm-tech/easy-byte-coder/wiki/agent%E6%B3%A8%E5%85%A5%E6%A1%88%E4%BE%8B:-%E6%B3%A8%E5%85%A5%E4%B8%80%E4%B8%AAspring-Bean%E5%B9%B6%E4%B8%94%E5%AE%9E%E7%8E%B0Service%E5%87%BA%E5%85%A5%E5%8F%82%E6%8B%A6%E6%88%AA)