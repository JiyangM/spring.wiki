### mysql 全文索引

#### 1、使用全文索引的条件

- MySQL 5.6 及以后的版本，MyISAM 和 InnoDB 存储引擎均支持全文索引;
- 只有字段的数据类型为 char、varchar、text 及其系列才可以建全文索引;

#### 2、关键字
- match
- against

#### 3、使用
- 限制最小搜索长度、最大搜索长度
- 表里至少要有 4 条以上的记录

#### 4、类型
- 自然语言全文索引
- 布尔全文索引

---

参考：

https://blog.csdn.net/mrzhouxiaofei/article/details/79940958




