#### Spring中的Resource接口，是一种策略模式的使用，接口本身定义了一些资源的策略 。

[Resource接口方法中](https://github.com/spring-projects/spring-framework/blob/master/spring-core/src/main/java/org/springframework/core/io/Resource.java)有一些特殊的处理

- default method

```java
default boolean isOpen() {
  return false;
}
default boolean isFile() {
  return false;
}
```
_接口中也可以有方法的实现！_

- @Nullable 

``` java
@Nullable
String getFilename();
```
_@Nullable作为方法的返回标识，在接收返回值时提示开发人员做相应的处理，对Null进行强制性的处理！_

#### 类图
![类图](https://github.com/JiyangM/spring/blob/master/resources/images/FileSystemResource.png)



![类图](https://github.com/JiyangM/spring/blob/master/resources/images/FileSystemResourceMethod.png)