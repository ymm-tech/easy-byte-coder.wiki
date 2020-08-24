## agent注入案例

注入一个spring Bean并且利用spring自身的环绕注解@Around 实现Service出入参拦截

创建一个plugin，名字为spring-plugin,具体代码详见 [springBean注入](https://github.com/ymm-tech/easy-byte-coder/tree/master/client/plugins/spring-plugin)

springPlugin代码

```java
@AutoService(TrafficHandler.class)
@ModifyClassName("org/springframework/context/support/AbstractApplicationContext")
@ResourceToImport({"io.manbang.easybytecoder.runtimecommonapi.utils.EasyByteCoderResourceObjectPool",
        "io.manbang.easybytecoder.plugin.springplugin.modify.runtime.RegisterAspectAdvice"})
public class SpringPlugin implements TrafficHandler {

    @ModifyMethod(methodName = "invokeBeanFactoryPostProcessors")
    public String modify() {
        return "RegisterAspectAdvice.registerAspect($1);";
    }
}

```

agent模式，需要继承TrafficHandler接口

各类注解解释，详见：[注解说明](../../注解说明)

在plguin项目文件pom中引入spring相关依赖

```
				<dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>5.2.7.RELEASE</version>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-aop</artifactId>
            <version>5.2.7.RELEASE</version>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>org.aspectj</groupId>
            <artifactId>aspectjrt</artifactId>
            <version>1.9.5</version>
            <scope>provided</scope>
        </dependency>
```

创建文件 RegisterAspectAdvice 用于注册bean

```java
package io.manbang.easybytecoder.plugin.springplugin.modify.runtime;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.config.BeanDefinition;
import org.springframework.beans.factory.config.ConfigurableListableBeanFactory;
import org.springframework.beans.factory.support.BeanDefinitionBuilder;
import org.springframework.beans.factory.support.BeanDefinitionRegistry;

/**
 * @author xujie
 */
public class RegisterAspectAdvice {
    public static void registerAspect( ConfigurableListableBeanFactory beanFactory) {
        Logger log = LoggerFactory.getLogger("RegisterAspectAdvice");
        log.info("注册参数切面");
        BeanDefinitionRegistry registry = (BeanDefinitionRegistry) beanFactory;
        BeanDefinition definition = BeanDefinitionBuilder.genericBeanDefinition("io.manbang.easybytecoder.plugin.springplugin.modify.runtime.ArgumentPrintAspect").getBeanDefinition();
        registry.registerBeanDefinition("argumentPrintAspect", definition);
    }
}
```



创建文件ArgumentPrintAspect被注册的bean的具体代码

```java
package io.manbang.easybytecoder.plugin.springplugin.modify.runtime;

import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.stereotype.Component;


/**
 * @author xujie
 */
@Slf4j
@Aspect
@Component
public class ArgumentPrintAspect {
    @Around("(@within(org.springframework.stereotype.Service) || @within(org.springframework.stereotype.Repository) || @within(org.springframework.stereotype.Controller))) " +
            "&& execution(public * *(..))")
    public Object printIoArgument(ProceedingJoinPoint point) throws Throwable {
        log.info("【入参】 {}", point.getArgs());
        Object result = point.proceed();
        log.info("【出参】 {}", result);
        return result;
    }
}

```

修改copyFile.sh中的路径

执行

```
mvn clean install
sh copyfile.sh
```

在vm启动参数中增加：

```
-javaagent:/Users/xujie/work/ymm/jar/agent.jar=plugins=springplugin.jar
```

其中/Users/xujie/work/ymm/jar/agent.jar为copyfile.sh中自定义的路径与jar包名



启动应用,建立一个Service并访问如：

```
@Service
public class TestService {
    public void test(String name){
        System.out.println("TestService test"+name);
    }
}

```



通过controller访问这个service 看到控制台打印

```
2020-08-24 16:12:12,363 INFO  [io.manbang.easybytecoder.plugin.springplugin.modify.runtime.ArgumentPrintAspect] [http-nio-21811-exec-2] 【入参】 xujie
TestService testxujie
2020-08-24 16:12:12,364 INFO  [io.manbang.easybytecoder.plugin.springplugin.modify.runtime.ArgumentPrintAspect] [http-nio-21811-exec-2] 【出参】 null

```

