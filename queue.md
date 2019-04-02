- #### LinkedBlockingQueue：

```java
// 容量大小
private final int capacity;

// 元素个数，因为有2个锁，存在竞态条件，使用AtomicInteger
private final AtomicInteger count = new AtomicInteger(0);

// 头结点
private transient Node<E> head;

// 尾节点
private transient Node<E> last;

// 拿锁
private final ReentrantLock takeLock = new ReentrantLock();

// 拿锁的条件对象
private final Condition notEmpty = takeLock.newCondition();

// 放锁
private final ReentrantLock putLock = new ReentrantLock();

// 放锁的条件对象
private final Condition notFull = putLock.newCondition();
```

##### LinkedBlockingQueue 使用2个锁，放锁和拿锁，锁实现是ReentrantLock，所以LinkedBlockingQueue的读写之间可以并行运行，但是单独针对读或者写来说是阻塞的。

```java
 public static void test1() {
        //当没有数据插入元素会阻塞当前线程
        try {
            OptionT.queue.take();
        } catch (Exception e) {
            e.printStackTrace();
        }
        //该句话一直没有打印出看来
        System.out.println("hello LinkedBlockingQueue");

        // 两个线程不发生阻塞
        ExecutorService service = Executors.newFixedThreadPool(2);
        service.execute(new Runnable() {
            @Override
            public void run() {
                try {
                    OptionT.queue.take();
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        });
        service.execute(new Runnable() {
            @Override
            public void run() {
                System.out.println("hello");
            }
        });
```
```java
    public static void test2() {
        //插入删除可并行执行
        ExecutorService service = Executors.newFixedThreadPool(2);

        for (int i = 0; i < 5; i++) {
            service.execute(new Task(i));
        }

        for (int i = 0; i < 5; i++) {
            service.execute(new Runnable() {
                @Override
                public void run() {
                    try {
                        System.out.println(OptionT.queue.take());
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }
            });
        }
    }

    public static class Task implements Runnable {

        private Integer i;

        public Task(Integer i) {
            this.i = i;
        }

        @Override
        public void run() {
            try {
                Thread.sleep(20);
                OptionT.queue.add(i + "");
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
```
```java
1
0
3
2
4
```

方法：

- take方法对于没数据的情况下会阻塞
- poll方法删除链表头结点
- remove方法删除指定的对象，需要注意的是remove方法由于要删除的数据的位置不确定，需要2个锁同时加锁。