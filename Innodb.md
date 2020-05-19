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

#### 1.查看缓冲池信息 

使用MySQL命令”show variables like ‘innodb%pool%’；“可以查看InnoDB缓存池的相关参数信息。

**InnoDB_buffer_pool_size**:用于设置InnoDB缓存池（InnoDB_buffer_pool)的大小。
InnoDB缓存池的大小对InnoDB整体性能影响较大，如果当前的MySQL服务器专门用于提供MySQL服务，应尽量增加InnoDB_buffer_pool_size的大小，把频繁访问的数据都放到内存中来，尽可能减少InnoDB对硬盘的访问，争取将InnoDB最大化成为一个内存型存储索引的访问，争取将InnoDB最大化成为一个内存存储引擎。

**InnoDB_buffer_pool_instances**:默认值是1，表示InnoDB缓存池被划分到一个区域。适当地增加该参数（例如将该参数值设置为2），此时InnoDB被划分成为两个区域，可以提升InnoDB的并发性能。如果InnoDB缓存池被划分成多个区域，建议每个区域不小于1GB的空间。

**InnoDB_additional_mem_pool_size**：指定InnoDB用来存储数据字典和其他内部数据结构的缓存大小，默认值是2MB。InnoDB表的个数越多，该参数的值就应该设置得越大；当InnoDB用完缓存空间时，InnoDB就会操作系统申请内存空间，并向错误日志写入一条警告信息。



