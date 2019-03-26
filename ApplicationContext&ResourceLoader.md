#### ApplicationContext的统一资源管理策略时如何实现的呢？通过下面的类图一探究竟。
![](https://github.com/JiyangM/spring/blob/master/resources/images/AbstractApplicationContext.png)

从左面的一条线路发现ApplicationContext继承了ResourcePatternResolver，
从右面的线路发现AbstractApplicationContext继承了DefaultResourceLoader。

所以可以这样理解：

**Resource扮演了ResourceLoader的角色。**