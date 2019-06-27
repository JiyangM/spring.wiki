_参考《java高并发编程详解》_

### 优点：

- 保证了并发编程的可见性；
- 保证了并发编程的有序性；

（1 . 保证了不同线程对该变量操作的内存可见性）

（2 . 禁止指令重排序）

### 原理：

- 每一个线程在运行时，都有自己的一个本地内存。
- 共享编程存在于主内存中。
- 当某个线程对共享编程操作的时候，首先将数据读入到本地内存中。
- 如果某个线程进行的是修改操作，则会强制将结果刷入到主内存中，并且其他线程的变量副本失效，需要重新到主内存中获取，从而保证了内存可见性。


### 使用场景：

- 可见性-开关控制

```java
 public static class Task implements Runnable {

        private volatile boolean init = true;

        @Override
        public void run() {
            while (init) {

            }
        }

        public void shutDown() {
            init = false;
        }
    }
```

当一个线程调用shutDown后，init 的值被更改，其他线程可见性原则会获取新的值。


- 顺序性 参考《顺序性原则》。

可以用volatile的地方：对一个变量，更新其值的时候不依赖于当前值，且该变量不会和其他一起构成一个不可变条件。

https://juejin.im/post/5a2b53b7f265da432a7b821c

