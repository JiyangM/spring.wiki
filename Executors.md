#### Executors 是一个工厂，里面定义了很多的静态方法。
```java
    public static ExecutorService newFixedThreadPool(int nThreads) {
        return new ThreadPoolExecutor(nThreads, nThreads,
                                      0L, TimeUnit.MILLISECONDS,
                                      new LinkedBlockingQueue<Runnable>());
    }

    public static ExecutorService newSingleThreadExecutor() {
        return new FinalizableDelegatedExecutorService
            (new ThreadPoolExecutor(1, 1,
                                    0L, TimeUnit.MILLISECONDS,
                                    new LinkedBlockingQueue<Runnable>()));
    }

    public static ExecutorService newCachedThreadPool() {
        return new ThreadPoolExecutor(0, Integer.MAX_VALUE,
                                      60L, TimeUnit.SECONDS,
                                      new SynchronousQueue<Runnable>());
    }

    public static ScheduledExecutorService newScheduledThreadPool(int corePoolSize) {
        return new ScheduledThreadPoolExecutor(corePoolSize);
    }
```

#### ThreadPoolExecutor的由来。

ThreadPoolExecutor


ThreadPoolExecutor 继承自AbstractExecutorService ,AbstractExecutorService实现了ExecutorService，ExecutorService继承自Executor。

#### 线程池核心参数和方法
```java
public class ThreadPoolExecutor extends AbstractExecutorService {
 private volatile long keepAliveTime;
 private volatile boolean allowCoreThreadTimeOut;
 private volatile int corePoolSize;
 private volatile int maximumPoolSize;
 private volatile ThreadFactory threadFactory;
 private final BlockingQueue<Runnable> workQueue;

    public static class CallerRunsPolicy implements RejectedExecutionHandler {
        public CallerRunsPolicy() { }

        public void rejectedExecution(Runnable r, ThreadPoolExecutor e) {
            if (!e.isShutdown()) {
                r.run();
            }
        }
    }

    public static class AbortPolicy implements RejectedExecutionHandler {
        public AbortPolicy() { }

        public void rejectedExecution(Runnable r, ThreadPoolExecutor e) {
            throw new RejectedExecutionException("Task " + r.toString() +
                                                 " rejected from " +
                                                 e.toString());
        }
    }

    public static class DiscardPolicy implements RejectedExecutionHandler {

        public DiscardPolicy() { }

        public void rejectedExecution(Runnable r, ThreadPoolExecutor e) {
        }
    }


    public static class DiscardOldestPolicy implements RejectedExecutionHandler {

        public DiscardOldestPolicy() { }

        public void rejectedExecution(Runnable r, ThreadPoolExecutor e) {
            if (!e.isShutdown()) {
                e.getQueue().poll();
                e.execute(r);
            }
        }
    }
}
```

#### Executors 创建具体线程的实例：
-  ##### 1.newFixedThreadPool 保持固定的活跃线程的数量。

```java
public static void main(String[] args) {
        ExecutorService executorService = Executors.newFixedThreadPool(2);

        //线程池的饱和策略
        System.out.println(service.getRejectedExecutionHandler());

        for (int i = 0; i < 10; i++) {
            service.execute(new Task(i));
            System.out.println("ActiveCount: " + service.getActiveCount());
            System.out.println("CompletedTaskCount: " + service.getCompletedTaskCount());
            System.out.println("QueueSize: " + service.getQueue().size());
            System.out.println("*****************************************");
        }
    }

    static class Task implements Runnable {

        int id;

        public Task(int id) {
            this.id = id;
        }

        @Override
        public void run() {
            try {
                Thread.sleep(50L);
                System.out.println("完成：" + id);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
```
_结果：_

```
java.util.concurrent.ThreadPoolExecutor$AbortPolicy@568db2f2
ActiveCount: 1
CompletedTaskCount: 0
QueueSize: 0
*****************************************
ActiveCount: 2
CompletedTaskCount: 0
QueueSize: 0
*****************************************
ActiveCount: 2
CompletedTaskCount: 0
QueueSize: 1
*****************************************
ActiveCount: 2
CompletedTaskCount: 0
QueueSize: 2
*****************************************
ActiveCount: 2
CompletedTaskCount: 0
QueueSize: 3
*****************************************
完成：1
完成：0
完成：3
完成：2
完成：4

```

结论：

- 活跃线程的数量不超过初始值。
- 当活跃线程达到初始值时，新的任务会放到LinkedBlockingDeque中，LinkedBlockingDeque并未初始化大小，所以是无界的队列。
- 核心线程数等于最大线程数。
- #### newFixedThreadPool 适用于线程数量基本稳定的情况，当线程数量不稳定时，比如大量的线程会不断地进入队列中，导致内存空间被占用。（此次引用一次[血案](https://zhuanlan.zhihu.com/p/32867181)）

设想当我们固定LinkedBlockingDeque的长度时，会发生什么变化

```java
   //创建一个固定线程的线程池
        ThreadPoolExecutor service = new ThreadPoolExecutor(2, 2, 0L, TimeUnit.MILLISECONDS, new LinkedBlockingDeque<>(1));
        //饱和策略
        System.out.println(service.getRejectedExecutionHandler());

        for (int i = 0; i < 5; i++) {
            service.execute(new Task(i));
            System.out.println("ActiveCount: " + service.getActiveCount());
            System.out.println("CompletedTaskCount: " + service.getCompletedTaskCount());
            System.out.println("QueueSize: " + service.getQueue().size());
            System.out.println("*****************************************");
        }
    }
```
结果：

```
java.util.concurrent.ThreadPoolExecutor$AbortPolicy@568db2f2
ActiveCount: 1
CompletedTaskCount: 0
QueueSize: 0
*****************************************
ActiveCount: 2
CompletedTaskCount: 0
QueueSize: 0
*****************************************
ActiveCount: 2
CompletedTaskCount: 0
QueueSize: 1
*****************************************
Exception in thread "main" java.util.concurrent.RejectedExecutionException: Task com.boot.example.guava.OptionT$Task@2d98a335 rejected from java.util.concurrent.ThreadPoolExecutor@16b98e56[Running, pool size = 2, active threads = 2, queued tasks = 1, completed tasks = 0]
	at java.util.concurrent.ThreadPoolExecutor$AbortPolicy.rejectedExecution(ThreadPoolExecutor.java:2063)
	at java.util.concurrent.ThreadPoolExecutor.reject(ThreadPoolExecutor.java:830)
	at java.util.concurrent.ThreadPoolExecutor.execute(ThreadPoolExecutor.java:1379)
	at com.boot.example.guava.OptionT.main(OptionT.java:31)
完成：0
完成：1
完成：2
```

通过上面的输出结果，我们发现当队列已经满时采用AbortPolicy这种饱和策略会抛出异常信息！

