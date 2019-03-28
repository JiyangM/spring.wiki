通常情况下，所有的 singleton 类型的Bean都会在容器创建后进行初始化，简单的说就是启动Jvm就开始创建（实际上是创建ApplicationContext的某个实现类实例之后）。

IoC支持所有的 singleton Bean在使用时再加载，这样做的好处是可以大大节省初始化的时间。但是如果你的应用对启动时间的长短并不敏感，建议让所有的 singleton 都启动时加载。这样可以在启动时就发现一些问题，而不是在运行很久直到使用时才由用户去触发这个问题。或者可以根据场景来使用决定是否延迟，例如开发时使用延迟加载，而在集成测试或上生产时关闭。

可以设置全局延迟加载，也可以设置某个Bean延迟加载：


```java
@Configuration
public class SysConfig {

    @Bean(initMethod = "init",destroyMethod = "destroy")
    @Lazy
    public ConfigBean configBean(){
        return new ConfigBean("A");
    }
}
```