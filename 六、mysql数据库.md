# Day15:python数据库

数据库：按照数据结构来，组织、管理、存储数据的仓库，可以和编程语言结合

## 1.MySQL安装

关系型数据库;
一般只要选择安装：
 - `choose a Setup Type：custom;`
 - `select Products and Features:MySQL Server 8.0;`
 - 其他一路next和execute就可以了

## SQL语句的基本语法

DDL：data definition language,数据定义语言：建库建表如create，修改库表alter，删除库表drop等，给数据仓库定义

DML：data manipulation language,数据库操作语言对数据的查询，插入，删除，更新操作，对数据内容进行操作

DCL:  data control language,数据库控制语言，对用户 的管理



#### 1.数据定义语言DDL

1.数据库操作

- 创建数据库：create database if not exists 数据库名
- 删除数据库：drop database 数据库名
- 查看数据库：show databases;
- 定义数据库字符集： create database if not exists 数据库名 default charset=utf8

2.数据表操作

- 创建表：`create table if not exists table(字段 字段类型(字段长度) [字段属性 [字段约束]);`
- 查看表：show tables;
- 查看表结构：desc table;
- 查看表创建语句：show create table;
- 删除表：drop table if not exists table_
- 修改表名：alter table table_old rename as table_new
- 修改字段名：alter table table_ change old\_字段  new\_字段 字段类型及属性
- 修改字段类型：alter table table_ modify 字段名 字段类型及属性
- 添加字段：alter table table_ add 字段名 字段类型及属性
- 删除字段： alter table table_ drop 字段名
- 约束：主键 ，唯一，自增长，外键：
  - create table if not exists table_(xxx primary key ,...)
  - create table if not exists table_(xxx primary key ,..., constraint 外键名称 foreign key(从表某字段) references 主表（主表某字段，这个字段需要有唯一性约束）)
  - alter table 从表名 add constraint 外键名称 foreign key(从表某字段) references 主表（主表某字段，这个字段需要有唯一性约束)
  - 1.两个表必须是InnoDB表;2.使用在外键关系的域（字段）必须为索引型(Index)。所以要为设置外键的字段建立index;3.使用在外键关系的两个域（字段）数据类型要相同。   
- mySQL引擎：innodb,myisam : create table MM(xxxxx)engine=InnoDB

功能对照表：

| 对比项     | MyISAM表          | InnoDB表                  |
| ---------- | ----------------- | ------------------------- |
| 事务处理   | 不支持            | 支持                      |
| 数据行锁定 | 不支持,只有表锁定 | 支持                      |
| 外键约束   | 不支持            | 支持                      |
| 表空间大小 | 相对小            | 相对大,最大是2倍          |
| 全文索引   | 支持              | 不支持                    |
| COUNT问题  | 无                | 执行COUNT(*)查询时,速度慢 |

#### 2.数据操作语言DML

数据库操作语言：insert，update，delete

- 添加数据：
  - 指定字段名添加：insert into table_(field1,fied2,field3...) values(value1,value2,value3...)
  - 不指定字段名，匹配所有列添加：insert into table_ values(value1,value2,vaule3...) #要与table列顺序全匹配
  - 添加多列数据：insert into table_ values (value1,value2,vaule3...),(value1,value2,vaule3...),...();
  - select 添加：INSERT INTO *table2* SELECT * FROM *table1;* 

- 删除数据：
  - 条件删除：delete from 表名 where condition；
  - 删除所有：delete from 表名；truncate 表名；truncate删除会重置索引

- 更新数据：
  - 条件更新：update 表名 set 字段1 = value1 ，字段2 = value2 where condition
  - 更新所有：update 表名 set 字段1 = value1 ，字段2 = value2

- 查询数据：
  - 查所有：select * from table_name;
  - 查指定列:select field1 ,field2 from table_name

- 查指定条件数据：

  - between...and ：查询在两个之间的记录

  - is null：查询为空的记录

  - is not null ：查询不为空的记录

  - like：模糊查询 `%,_,*`模糊匹配

    | 模式       | 描述                                                         |
    | ---------- | ------------------------------------------------------------ |
    | ^          | 匹配输入字符串的开始位置。如果设置了 RegExp 对象的 Multiline 属性，^ 也匹配 '\n' 或 '\r' 之后的位置。 |
    | $          | 匹配输入字符串的结束位置。如果设置了RegExp 对象的 Multiline 属性，$ 也匹配 '\n' 或 '\r' 之前的位置。 |
    | .          | 匹配除 "\n" 之外的任何单个字符。要匹配包括 '\n' 在内的任何字符，请使用象 '[.\n]' 的模式。 |
    | [...]      | 字符集合。匹配所包含的任意一个字符。例如， '[abc]' 可以匹配 "plain" 中的 'a'。 |
    | [^...]     | 负值字符集合。匹配未包含的任意字符。例如， '[^abc]' 可以匹配 "plain" 中的'p'。 |
    | p1\|p2\|p3 | 匹配 p1 或 p2 或 p3。例如，'z\|food' 能匹配 "z" 或 "food"。'(z\|f)ood' 则匹配 "zood" 或 "food"。 |
    | *          | 匹配前面的子表达式零次或多次。例如，zo* 能匹配 "z" 以及 "zoo"。* 等价于{0,}。 |
    | +          | 匹配前面的子表达式一次或多次。例如，'zo+' 能匹配 "zo" 以及 "zoo"，但不能匹配 "z"。+ 等价于 {1,}。 |
    | {n}        | n 是一个非负整数。匹配确定的 n 次。例如，'o{2}' 不能匹配 "Bob" 中的 'o'，但是能匹配 "food" 中的两个 o。 |
    | {n,m}      | m 和 n 均为非负整数，其中n <= m。最少匹配 n 次且最多匹配 m 次。 |

  - in : 查询在某个集合内的

  - and：条件1 and 条件二 ：查询同时满足条件1 和条件2的所有记录

  - or : 条件1 or 条件二 ：查询满足条件1 或条件2的所有记录
  - not ：条件1 not 条件二 ：查询满足条件1 且不满足条件2的所有记录
  - `xor` 异或：条件1 `xor` 条件二 ：查询不同时满足条件1 和条件2的所有记录
  - 算术运算符：`大于：>, 小于：< ,等于 =, 大于等于：>= ,小于等于<= ,不等于<>`

- 分组查询：`group by` 分组查询属于聚合函数，可以和count，average,sum等一起使用

  - select * from table_name group by 字段

- 分页查询：

  - 每页显示记录数page_number：select * from commodity limit (page-1)*page_number,page_number

- 排序：`order by  + asc(升序)/desc(降序)`

- 子查询：内层查询的结果作为另外一个查询的条件；select * from xxx where id = (select cc from aa)

- 连接查询：内连接（inner join...on），外连接（左外连接：left join ...on ,右外连接 right join ...on），全连接（full join...on）

> 小知识：Where子句中使用的连接语句，在数据库语言中，被称为隐性连接。Inner join……on子句产生的连接称为显性连接。（其他Join参数也是显性连接）Where 和Inner join产生的连接关系，没有本质区别，结果也一样。但是！隐性连接随着数据库语言的规范和发展，已经逐渐被淘汰，比较新的数据库语言基本上已经抛弃了隐性连接，全部采用显性连接了。在 SQL-92 标准中，内联接可在 FROM 或 WHERE 子句中指定。这是 WHERE 子句中唯一一种 SQL-92 支持的联接类型。WHERE 子句中指定的内联接称为旧式内联接。

- 聚合函数：sum(),avg(),count(),max(),min()

> 注意：如果统计的列中只有NULL值，那么MAX和MIN就返回NULL 
>
> 注意：sum和avg函数---求和与求平均！！表中列值为null的行不参与计算,要想列值为NULL的行也参与组函数的计算，必须使用IFNULL函数对NULL值做转换。 

[MySQL最常用分组聚合函数]: https://www.cnblogs.com/geaozhang/p/6745147.html	"讲解很好包括用法和注意事项"

