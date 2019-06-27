##### 1.HashMap 线程不安全。

##### 2.HashTable 效率低下。

HashTable使用synchronized保证线程安全，在线程竞争激烈的情况下效率很低。因为如果一个线程访问HashTable 的synchronized方法，其他线程就要进入阻塞或者轮训状态，既不能读也不能写。

##### 3.ConcurrentHashMap （锁分段，不是同一分段的数据竞争不同的锁，减少了锁竞争）

假如容器里有多把锁，每一把锁用于锁容器其中一部分数据，那么当多线程访问容器里不同数据段的数据时，线程间就不会存在锁竞争，从而可以有效提高并发访问效率，这就是ConcurrentHashMap所使用的锁分段技术。首先将数据分成一段一段地存储，然后给每一段数据配一把锁，当一个线程占用锁访问其中一个段数据的时候，其他段的数据也能被其他线程访问。

https://www.ibm.com/developerworks/cn/java/java-lo-concurrenthashmap/index.html