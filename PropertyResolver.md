![](https://github.com/JiyangM/spring/blob/master/resources/images/PropertySourcesPropertyResolver.png)

#### PropertyResolver 主要功能：
- 通过name获取属性值；
- 替换占位符；

#### PropertySourcesPropertyResolver 内部维护资源属性列表，根据之前的继承关系，对属性进行操作：
```java
	@Nullable
	private final PropertySources propertySources;
```