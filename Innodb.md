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
### mysql内存结构-缓冲池

- 缓冲池（InnoDB buffer pool）
  - data page
  - index page
  - insert buffer
  - lock info 
  - 自适应哈希索引
  - 数据字典信息
- 重做日志缓冲（redo log buffer）
- 额外的缓冲池


