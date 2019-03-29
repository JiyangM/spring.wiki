### 多线程实现的基础Runnable接口。

```java
@FunctionalInterface
public interface Runnable {
    public abstract void run();
}
```


```java
 new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("hello");
            }
        });
```