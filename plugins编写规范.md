## plugins编写规范

### SPI规约

plugins包含多个plugin,每个plugin可单独配置对应用不同的aop切点,执行不同代码

plugin由java spi实现，所以需要在Resource/META-INF/services文件夹下，进行配置，针对attach与agent模式建立不同的文件名，内容则是继承该文件名接口的类,此类是Plugin的入口



Agent模式文件名：<font color=red>io.manbang.zodiac.traffichandler.TrafficHandler</font>

Attach模式文件名:<font color=red> io.manbang.zodiac.traffichandler.AttachTrafficHandler</font>

agent模式文件如下：

```
main
└── resources
    └── META-INF
        └── services
            └── io.manbang.zodiac.traffichandler.TrafficHandler
```

attach 模式文件如下:

```
main
└── resources
    └── META-INF
        └── services
            └── io.manbang.zodiac.traffichandler.AttachTrafficHandler
```



## 