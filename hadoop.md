### Hadoop

- HDFS：分布式文件系统
- MAPREDUCE：分布式运算程序开发框架
- HIVE：基于大数据技术（文件系统+运算框架）的SQL数据仓库工具
- HBASE：基于HADOOP的分布式海量数据库
- ZOOKEEPER：分布式协调服务基础组件
- Flume：日志数据采集框架

### 集群部署

-  hadoop-env.sh （配置JAVA_HOME）
-  core-site.xml （配置nameNode）
-  hdfs-site.xml（dfs.namenode.name.dir 、dfs.datanode.data.dir）
-  mapred-site.xml（mapreduce.framework.name配置mapreduce资源管理器yarn）
-  yarn-site.xml（yarn.resourcemanager.hostname）

---

### HDFS

- HDFS中的文件在物理上是分块存储（block），块的大小可以通过配置参数( dfs.blocksize)来规定，默认大小在hadoop2.x版本中是128M，老版本中是64M

- HDFS文件系统会给客户端提供一个统一的抽象目录树，客户端通过路径来访问文件，形如：hdfs://namenode:port/dir-a/dir-b/dir-c/file.data

- 目录结构及文件分块位置信息(元数据)的管理由namenode节点承担
——namenode是HDFS集群主节点，负责维护整个hdfs文件系统的目录树，以及每一个路径（文件）所对应的block块信息（block的id，及所在的datanode服务器）


- 文件的各个block的存储管理由datanode节点承担
---- datanode是HDFS集群从节点，每一个block都可以在多个datanode上存储多个副本（副本数量也可以通过参数设置dfs.replication，默认是3）


### hdfs的工作机制

- 1.HDFS集群分为两大角色：NameNode、DataNode  (Secondary Namenode)
- 2.NameNode负责管理整个文件系统的元数据
- 3.DataNode 负责管理用户的文件数据块
- 4.文件会按照固定的大小（blocksize）切成若干块后分布式存储在若干台datanode上
- 5.每一个文件块可以有多个副本，并存放在不同的datanode上
- 6.Datanode会定期向Namenode汇报自身所保存的文件block信息，而namenode则会负责保持文件的副本数量
- 7.HDFS的内部工作机制对客户端保持透明，客户端请求访问HDFS都是通过向namenode申请来进行

### namenode对数据的管理采用了三种存储形式：
- 内存元数据(NameSystem)
- 磁盘元数据镜像文件
- 数据操作日志文件（可通过日志运算出元数据）

当客户端对hdfs中的文件进行新增或者修改操作，操作记录首先被记入edits日志文件中，当客户端操作成功后，相应的元数据会更新到内存meta.data中

### HDFS读写流程
写详细步骤：
- 1.客户端向NameNode发出写文件请求。
- 2.检查是否已存在文件、检查权限。若通过检查，直接先将操作写入EditLog，并返回输出流对象。 
（注：WAL，write ahead log，先写Log，再写内存，因为EditLog记录的是最新的HDFS客户端执行所有的写操作。如果后续真实写操作失败了，由于在真实写操作之前，操作就被写入EditLog中了，故EditLog中仍会有记录，我们不用担心后续client读不到相应的数据块，因为在第5步中DataNode收到块后会有一返回确认信息，若没写成功，发送端没收到确认信息，会一直重试，直到成功）
- 3.client端按128MB的块切分文件。
- 4.client将NameNode返回的分配的可写的DataNode列表和Data数据一同发送给最近的第一个DataNode节点，此后client端和NameNode分配的多个DataNode构成pipeline管道，client端向输出流对象中写数据。client每向第一个DataNode写入一个packet，这个packet便会直接在pipeline里传给第二个、第三个…DataNode。 
（注：并不是写好一个块或一整个文件后才向后分发）
- 5.每个DataNode写完一个块后，会返回确认信息。 
（注：并不是每写完一个packet后就返回确认信息，个人觉得因为packet中的每个chunk都携带校验信息，没必要每写一个就汇报一下，这样效率太慢。正确的做法是写完一个block块后，对校验信息进行汇总分析，就能得出是否有块写错的情况发生）
- 6.写完数据，关闭输输出流。
- 7.发送完成信号给NameNode。 
（注：发送完成信号的时机取决于集群是强一致性还是最终一致性，强一致性则需要所有DataNode写完后才向NameNode汇报。最终一致性则其中任意一个DataNode写完后就能单独向NameNode汇报，HDFS一般情况下都是强调强一致性）


读详细步骤：

- 1.client访问NameNode，查询元数据信息，获得这个文件的数据块位置列表，返回输入流对象。
- 2.就近挑选一台datanode服务器，请求建立输入流 。
- 3.DataNode向输入流中中写数据，以packet为单位来校验。
- 4.关闭输入流

---
### Mapreduce shuffle

shuffle是MR处理流程中的一个过程，它的每一个处理步骤是分散在各个map task和reduce task节点上完成的，整体来看，分为3个操作：

- 1、分区partition
- 2、Sort根据key排序
- 3、Combiner进行局部value的合并

详细过程
- 1、maptask收集我们的map()方法输出的kv对，放到内存缓冲区中
- 2、从内存缓冲区不断溢出本地磁盘文件，可能会溢出多个文件
- 3、多个溢出文件会被合并成大的溢出文件
- 4、在溢出过程中，及合并的过程中，都要调用partitoner进行分组和针对key进行排序
- 5、reducetask根据自己的分区号，去各个maptask机器上取相应的结果分区数据
- 6、reducetask会取到同一个分区的来自不同maptask的结果文件，reducetask会将这些文件再进行合并（归并排序）
- 7、合并成大文件后，shuffle的过程也就结束了，后面进入reducetask的逻辑运算过程（从文件中取出一个一个的键值对group，调用用户自定义的reduce()方法）

Shuffle中的缓冲区大小会影响到mapreduce程序的执行效率，原则上说，缓冲区越大，磁盘io的次数越少，执行速度就越快 
缓冲区的大小可以通过参数调整,  参数：io.sort.mb  默认100M）

https://blog.csdn.net/bingduanlbd/article/details/51933914

### Mapreduce数据倾斜原因和解决方案
https://blog.csdn.net/WYpersist/article/details/80213811
https://blog.csdn.net/wypersist/article/details/79797075


###  MAPREDUCE中的Combiner
- combiner是MR程序中Mapper和Reducer之外的一种组件
- combiner组件的父类就是Reducer
- combiner和reducer的区别在于运行的位置：
- Combiner是在每一个maptask所在的节点运行Reducer是接收全局所有Mapper的输出结果；
- combiner的意义就是对每一个maptask的输出进行局部汇总，以减小网络传输量
具体实现步骤：
1、自定义一个combiner继承Reducer，重写reduce方法
2、在job中设置：  job.setCombinerClass(CustomCombiner.class)
- combiner能够应用的前提是不能影响最终的业务逻辑
而且，combiner的输出kv应该跟reducer的输入kv类型要对应起来

---

