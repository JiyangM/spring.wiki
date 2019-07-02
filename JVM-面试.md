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

重排序在多线程的环境下会产生线程安全问题，比如 一个boolean 类型变量A，if(A)=true 时执行某段逻辑，执行完后将这个值设为false 保证不再被执行。这段代码这多线程环境下可能就会有问题，当线程A执行这个逻辑期间，线程B得到的变量值还是true

### 内存屏障？

答：内存屏障，又称内存栅栏，是一组处理器指令，用于实现对内存操作的顺序限制。

### 类加载器是如何加载 class 文件的？

