 - 支持事物
 - 行锁
 - 外键
 - mvcc
 - 隔离级别
 - 插入缓冲
 - 二次写
 - 自适应哈希索引
 - 欲读
 - 聚簇索引

---

A:一个master 线程（innodb 几乎在这个线程上实现有所有功能）

B:一个lock 监控线程

C:一个错误监控线程

D:四个IO线程(insert buffer thread\log thread\write thread\read thread)

---
![缓冲池](https://github.com/JiyangM/spring/blob/master/resources/images/inndob.png)
