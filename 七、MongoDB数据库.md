# MongoDB数据库

NOSQL，指菲关系型数据库。Not Only SQL的缩写，是不同于传统的关系型数据库管理系统的统称。

NOSQL用于超大规模数据的存储。

主要解决：

- 对数据库高并发需求
- 对海量数据的高效率存储和访问的需求
- 对数据库的高可扩展性和高可用性的需求（分布式）

几种常见的NOSQL数据库：

- Key-value：memcache ,redis
- 文档型：MongoDB（humongous-->海量的）
- 列式：hbase
- 图：Neo4j

什么是MongoDB：

​	取自“humongous”（海量的）,是由10gen开发并维护的一种开源，高性能，可扩展，无模式，面向文档(document-oriented)的数据库，其内存储的是一种 JSON-like结构化数据。它介于关系数据库和非关系数据库之间，是非关系数据库中最像关系数据库的。

优点：

- 弱一致性   
- 文档结构的存储方式   
- 内置GridFS（分布式文件系统）

缺点：

- 不支持事务   
- 空间占用大？

### MongoDB安装：

​	01->打开MongoDB的.msi后缀名安装包，安装到指定的目录下
	02->将MongoDB安装目录下的bin目录添加到系统环境变量中
	03->在mongoDB安装目录下创建一个data、log文件夹，并创建一个mong.conf文件，内容如下：
		dbpath=D:\MongoDB\data\db #数据库路径 自己对应自己安装的  
		logpath=D:\MongoDB\logs\mongo.cfg #日志输出文件路径 自己对应自己电脑的   
		logappend=true #错误日志采用追加模式    
		journal=true #启用日志文件，默认启用    
		quiet=true #这个选项可以过滤掉一些无用的日志信息，若需要调试使用请设置为false    
		port=27017 #端口号 默认为27017 
	04->添加MongoDB系统服务
		mongod --config "C:\software\MongoDB\mongo.conf" --install --serviceName "MongoDB"
	05->开启系统服务
		net start MongoDB
	06->若服务开启失败，需移除服务重新安装
		mongod --remove
		
​	







## MongoDB基本用法：

在命令行中执行：mongo;

查看数据库：	 show dbs;第一次会显示默认的三个库；未使用的数据库不会显示;因为未使用数据库只有在逻辑上存在，并没有产生真正意义上的物理数据，必须调用db.createCollection()才会真正创建物理的

查看当前使用数据库：

```
>db 
```

创建数据库：

```
>use database_name;这个在mongo里面就是创建数据库
>use database_name;当这个数据库已经存在时就说切换数据库操作
```


创建数据表：在mongo中数据表就是集合，表就是集合

```
> db.createCollection("students")
> db.createCollection("students",{"max":200,"size":1024})
```

查看数据表：

```
> show tables； 查看当前库下哪些表
> show collections; 因为MongoDB的表也是集合，用这个查看集合就是查看表
```

删除数据库：

```
> db.dropDatabase() # db代表的使用的当前数据库，这样直接删除当前数据库
```

删除数据表：

```
>db.students.drop() #通过库引用到表，再调用删除drop()函数
```



### MongoDB常见数据类型：

- String : 这是最常用的数据类型来存储数据。在MongoDB中的字符串必须是有效的UTF-8。
- Integer : 这种类型是用来存储一个数值。整数可以是32位或64位，这取决于您的服务器。
- Boolean : 此类型用于存储一个布尔值 (true/ false) 。
- Double : 这种类型是用来存储浮点值。
- Min/ Max keys : 这种类型被用来对BSON元素的最低和最高值比较。
- Arrays : 使用此类型的数组或列表或多个值存储到一个键。
- Timestamp : 时间戳。这可以方便记录时的文件已被修改或添加。
- Object : 此数据类型用于嵌入式的文件。
- Null : 这种类型是用来存储一个Null值。
- Symbol : 此数据类型用于字符串相同，但它通常是保留给特定符号类型的语言使用。
- Date : 此数据类型用于存储当前日期或时间的UNIX时间格式。可以指定自己的日期和时间，日期和年，月，日到创建对象。
- Object ID : 此数据类型用于存储文档的ID。在mongo的每一个文档都有一个id字段。
- Binary data : 此数据类型用于存储二进制数据。
- Code : 此数据类型用于存储到文档中的JavaScript代码。
- Regular expression : 此数据类型用于存储正则表达式





### MongoDB数据操作：



#### 添加数据：

​	添加数据使用 insert()或者save()函数进行添加：一般使用insert()方法；

```
> use myschool
switched to db myschool
> db.createCollection("score")
{ "ok" : 1 }
> show collections;
score
> db.score.insert({"name":"张三","subject":"数学","score":90}) #使用db.mytable.insert()
WriteResult({ "nInserted" : 1 })
> db.score.save({"name":"张三","subject":"数学","score":90})))
WriteResult({ "nInserted" : 1 })
#插入多条数据
>db.score.insert([{name:"张三",subject:"地理",score:88},{name:"李四",subject:"语文",score:87}]) 
BulkWriteResult({
        "writeErrors" : [ ],
        "writeConcernErrors" : [ ],
        "nInserted" : 2,
        "nUpserted" : 0,
        "nMatched" : 0,
        "nModified" : 0,
        "nRemoved" : 0,
        "upserted" : [ ]
})
```

#### 查看数据：

​	注意可以添加相同的数据，他们只是 `ObjectId`不同

```
> db.score.find()
{ "_id" : ObjectId("5b025e325f7924e058677e10"), "name" : "张三", "subject" : "数学", "score" : 90 }
{ "_id" : ObjectId("5b025e815f7924e058677e11"), "name" : "张三", "subject" : "数学", "score" : 90 }
>
```

#### 更新数据：

​	更新操作使用`{$set:{}}`去执行更新操作，如果直接在后面就会覆盖掉以前的匹配到的所有数据

`db.collectionName.update(condition,{$set:data})`修改和condition条件匹配的数据，只修改单条

`db.collectionName.updata(condition,data)`直接将匹配到的数据替换成data，只修改单条

`db.collectionName.updata(condition,{$set:data},{multi:true})`修改和condition条件匹配的数据，修改多条

`db.collectionName.save({"_id":ObjectId(xxxxx),xxx:"xxx",.....})`修改和规定id相匹配的数据，如果匹配成功，则直接替换

`db.collectionName.save({......data})` 直接添加数据data

```
#这个直接替换，用后面的替换前面的
> db.score.update({name:"jack"},{name:"lisi",subject:"数学",score:20})
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })

> db.score.update({score:44},{$set:{score:455}}) # 只匹配一条数据
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })
> db.score.find().pretty();
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba5"),
        "name" : "Rose",
        "age" : 20
}
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba6"),
        "name" : "张三",
        "subject" : "地理",
        "score" : 40
}
{ "_id" : ObjectId("5b026a7db2f35e6ca4e21ba7"), "name" : "jack" }
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba8"),
        "name" : "李四",
        "subject" : "地理",
        "score" : 455
}
```

更新多条数据，需要在后面加上参数`{multi:true}`

```
> db.score.find().pretty();
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba5"),
        "name" : "Rose",
        "age" : 20
}
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba6"),
        "name" : "张三",
        "subject" : "地理",
        "score" : 20
}
{ "_id" : ObjectId("5b026a7db2f35e6ca4e21ba7"), "name" : "jack" }
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba8"),
        "name" : "李四",
        "subject" : "地理",
        "score" : 455
}
> db.score.update({score:20},{$set:{score:4533435}}) ###没有加上多条匹配只有一条修改
WriteResult({ "nMatched" : 1, "nUpserted" : 0, "nModified" : 1 })

> db.score.find().pretty();
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba5"),
        "name" : "Rose",
        "age" : 20
}
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba6"),
        "name" : "张三",
        "subject" : "地理",
        "score" : 2331112
}
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba7"),
        "name" : "lisi",
        "subject" : "数学",
        "score" : 2331112
}
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba8"),
        "name" : "李四",
        "subject" : "地理",
        "score" : 455
}
## 加上了就匹配所有符合项修改了。这里面就匹配了两个
> db.score.update({score:2331112},{$set:{score:22}},{multi:true})
WriteResult({ "nMatched" : 2, "nUpserted" : 0, "nModified" : 2 })
```

save()就是替换原有的，没有更新部分字段的功能：save会直接根据`"_id"`匹配：如果匹配不到就直接添加

```
 db.score.save({"_id" : ObjectId("5b026a7db2f35e6ca4e21ba8"),name:"小明",subject:"物理"})
```

#### 删除数据

`db.collectionName.remove(condition,1/true) ；condition`删除条件，只删除匹配到的一条数据；

`db.collectionName.remove(condition) ；`删除所有匹配条件的数据

`db.collectionName.remove({});`删除所有数据，清空数据

```
> db.score.find().pretty();                                               
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba5"),
        "name" : "Rose",
        "age" : 20
}
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba6"),
        "name" : "张三",
        "subject" : "地理",
        "score" : 22
}
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba7"),
        "name" : "lisi",
        "subject" : "数学",
        "score" : 22
}
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba8"),
        "name" : "小明",
        "subject" : "物理"
}
> db.score.remove({name:'lisi'},1)
WriteResult({ "nRemoved" : 1 })
```

导入数据：

`mongoimport --db test --collection school --drop --file dirfile\xxx`  

#### 查找数据：find

```
> db.score.find() # 查所有数据
{ "_id" : ObjectId("5b026a7db2f35e6ca4e21ba5"), "name" : "Rose", "age" : 20 }
{ "_id" : ObjectId("5b026a7db2f35e6ca4e21ba6"), "name" : "张三", "subject" : "地理", "score" : 22 }
{ "_id" : ObjectId("5b026a7db2f35e6ca4e21ba8"), "name" : "小明", "subject" : "物理" }
> db.score.findOne() # 查询一个数据，返回第一个
{
        "_id" : ObjectId("5b026a7db2f35e6ca4e21ba5"),
        "name" : "Rose",
        "age" : 20
}
```

##### MongoDB 与 RDBMS Where 语句比较

| 操作     | 格式                     | 范例                                        | RDBMS中的类似语句       |
| -------- | ------------------------ | ------------------------------------------- | ----------------------- |
| 等于     | `{<key>:<value>}`        | `db.col.find({"by":"菜鸟教程"}).pretty()`   | `where by = '菜鸟教程'` |
| 小于     | `{<key>:{$lt:<value>}}`  | `db.col.find({"likes":{$lt:50}}).pretty()`  | `where likes < 50`      |
| 小于等于 | `{<key>:{$lte:<value>}}` | `db.col.find({"likes":{$lte:50}}).pretty()` | `where likes <= 50`     |
| 大于     | `{<key>:{$gt:<value>}}`  | `db.col.find({"likes":{$gt:50}}).pretty()`  | `where likes > 50`      |
| 大于等于 | `{<key>:{$gte:<value>}}` | `db.col.find({"likes":{$gte:50}}).pretty()` | `where likes >= 50`     |
| 不等于   | `{<key>:{$ne:<value>}}`  | `db.col.find({"likes":{$ne:50}}).pretty()`  | `where likes != 50`     |

逻辑查询：

1.条件与(and)：在 find() 方法，如果通过多个键分离','，那么 MongoDB 处理 AND 条件。AND 基本语法如下所示： `db.collectionName.find({key1:condition1,key2:condition2})` 这个就是查找出符合condition1并且符合condition2的所有数据

```
db.grade_1_3.find({"age":{$gt:4},"age":{$lt:7}})
或者写成：
db.grade_1_3.find({"age":{$gt:4,$lt:7}})
```

2.条件或(or)：`db.collectionName.find({$or[condition1,condition2,....]})`

示例：`condition1 = {subject:"化学"}，condition2={subject:"化学"}`

```
db.grade_1_3.find({$or:[{"age":4},{"age":6}]})
或者
db.grade_1_3.find({"age":{$in:[4,6]}})
```

3.and和or一起使用：

```
#查找学科为语文或者化学大于87的数据
db.score.find({$or:[{subject:"化学"},{subject:"语文"}],score:{$gt:87}}).pretty()
```

4.限定返回值：

```
db.grade_1_3.find({"sex":0},{age:1,_id:0}) # 先过滤sex为零，然后只返回age这一行
```

分页和跳过：

```
> db.score.find().limit(2).skip(4)
{ "_id" : ObjectId("5b0282d0b2f35e6ca4e21bb9"), "name" : "李四", "subject" : "政治", "score" : 45 }
{ "_id" : ObjectId("5b0282d0b2f35e6ca4e21bba"), "name" : "王五", "subject" : "政治", "score" : 30 } 	
> db.score.find().limit(2).skip(4)
{ "_id" : ObjectId("5b0282d0b2f35e6ca4e21bb9"), "name" : "李四", "subject" : "政治", "score" : 45 }
{ "_id" : ObjectId("5b0282d0b2f35e6ca4e21bba"), "name" : "王五", "subject" : "政治", "score" : 30 }
```

[MongoDB入门系列（三）：查询（SELECT）]: https://www.cnblogs.com/chenmh/p/8426527.html	"简单易懂的查询使用文档"
[MongoDB 文章目录]: http://www.cnblogs.com/chenmh/	"非常nice的MongoDB文章"

