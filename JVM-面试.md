https://www.cnblogs.com/wmyskxz/p/9045972.html

https://www.jianshu.com/p/54eb60cfa7bd


### Java 虚拟机是如何判定两个 Java 类是相同的？

 Java 虚拟机是如何判定两个 Java 类是相同的。Java 虚拟机不仅要看类的全名是否相同，还要看加载此类的类加载器是否一样。只有两者都相同的情况，才认为两个类是相同的。即便是同样的字节代码，被不同的类加载器加载之后所得到的类，也是不同的。比如一个 Java 类

``` java
 public void testClassIdentity() { 
    String classDataRootPath = "C:\\workspace\\Classloader\\classData"; 
    FileSystemClassLoader fscl1 = new FileSystemClassLoader(classDataRootPath); 
    FileSystemClassLoader fscl2 = new FileSystemClassLoader(classDataRootPath); 
    String className = "com.example.Sample"; 	
    try { 
        Class<?> class1 = fscl1.loadClass(className); 
        Object obj1 = class1.newInstance(); 
        Class<?> class2 = fscl2.loadClass(className); 
        Object obj2 = class2.newInstance(); 
        Method setSampleMethod = class1.getMethod("setSample", java.lang.Object.class); 
        setSampleMethod.invoke(obj1, obj2); 
    } catch (Exception e) { 
        e.printStackTrace(); 
    } 
 }
```
### 对象分配规则？

### JVM指令重排序？

在执行程序时，为了提供性能，处理器和编译器常常会对指令进行重排序，但是不能随意重排序，不是你想怎么排序就怎么排序，它需要满足以下两个条件： 

1. 在单线程环境下不能改变程序运行的结果； 
2. 存在数据依赖关系的不允许重排序

重排序会产生问题，比如一个boolean类型的变量初始值是false，然后后面是一段业务逻辑，执行完后将boolean的值置为true，当指令重排序的时候可能会将业务顺序和变量赋值的顺序调整，这样的话就会有问题。

volatile 保证了原子可见性和顺序性，实现参见：

https://github.com/JiyangM/spring/wiki/volatile


### 内存屏障？

答：内存屏障，又称内存栅栏，是一组处理器指令，用于实现对内存操作的顺序限制。

### 类加载器是如何加载 class 文件的？

