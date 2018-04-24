# Day2:Python程序基本组成

## 1.Python中的注释

- 单行注释 使用#

- 多行注释使用三个单引号或者三个双引号 

  ```
  '''
  注释内容
  '''
  或
  """
  注释内容
  """
  ```

  ​

## 2.Python中的输出

### print输出:

- print语法形式 ：print  表达式1，表达式2，表达式3，......，表达式n;使用“+”连接；可以使用反引号转译\` 

  （**注意：print  在对字符串使用 +号时是连接，在对数值使用+号时是加号执行的是加法运算**）

  ```
  输入：
  num1 = raw_input("请输入数字1：")
  num2 = raw_input("请输入数字2：")
  result = int(num1)+int(num2)
  intNum1 = int(num1)
  intNum2 = int(num2)
  print "字符串连接是：",num1+num2
  print "数值连接是：",intNum1+intNum2
  输出：
  请输入数字1：3
  请输入数字2：4
  字符串连接是： 34
  数值连接是： 7
  ```

  ​

  ```
  ## 直接都是字符串
  str1 = '罚抄'
  str2 = '3'
  str3 = '遍'
  print str1+str2+str3

  str1 = '罚抄'
  str2 = 3
  str3 = '遍'
  ##使用反引号转义
  print str1+`str2`+str3
  ##使用string方法进行数据类型转换
  print str1+str(str2)+str3
  ```

- 格式化输出：print "提示字符 格式化 提示话" 常用的 %s %d %f ；占位符宽度可以指定；

  ```
  print "%[-][number][.number][s,d,f]"%("variable")
  ```

  示例如下：

  ```
  #1.字符串占位符 %s
  print "His name is %s"%"jack"
  #2.整数占位符 %d
  print "He is %d years old"%20
  #3.浮点占位符 %f
  print "His weight is %f kg"%180.2
  print "His weight is %.3f kg"%180.2
  #4.指定占位符宽度 通过%[-左对齐][数值指定宽度]s
  print "Name:%10s Age:%8d Height:%8.2f"%("jack",25,183)
  #使用左对齐 “-”打印格式统一好看
  #  print "%[-][number][.number][s,d,f]"%("variable")
  print "Name:%-10s Age:%-8d Height:%-8.2f"%("jackoqdfa",25,183)
  print "Name:%-10s Age:%-8d Height:%-8.2f"%("jacsafk",25,183)
  print "Name:%-10s Age:%-8d Height:%-8.2f"%("jasdddsack",25,183)
  print "Name:%-10s Age:%-8d Height:%-8.2f"%("zxck",25,183)
  ```

  输出内容：

  ```
  His name is jack
  He is 20 years old
  His weight is 180.200000 kg
  His weight is 180.200 kg
  Name:      jack Age:      25 Height:  183.00
  Name:jackoqdfa  Age:25       Height:183.00  
  Name:jacsafk    Age:25       Height:183.00  
  Name:jasdddsack Age:25       Height:183.00  
  Name:zxck       Age:25       Height:183.00  
  ```

- print3打印必须是带括号print()

### format():让格式输出更清晰

```
print "{0} is {1} years old".format("jack",20)
print "{1} is {0} years old".format(20,"jack")
输出：
jack is 20 years old
jack is 20 years old
输入：
boy  = ["jack",20]
girl = ["Miki",18]
print "{0[0]} is {0[1]} years old,{1[0]} is {1[1]} years old ".format(boy,girl)
输出：
jack is 20 years old,Miki is 18 years old
```

进阶设置占位符大小和居中：

```
#设置格式化，把三个变量指定宽度
"{:20}\t{:28}\t{:32}".format("asdfa","asdf","sds")
#设置格式化，把三个变量指定宽度，并设置为居中
"{:^20}\t{:^28}\t{:^32}".format("asdfa","asdf","sds")
```



## 3.Python中的输入

### raw_input()输入使用：

*得到的是字符串

input()：读取一个合法的python表达式：只进行数学计算时可以使用。否者用raw_input();

```
num3 = input("10+5:")
print(type(num3))
print(num3)
输出：
10+5:10+5
<type 'int'>
15
```

在Python3中input()接收字符串类型了；所以一般用raw_input();



## 4.Python容器数据类型

`List,Tuple,Dictionary,Set` 四个；

### 1.列表--List []

列表可以存储多个不同类型的数据

1. 列表创建：一个简单创建，一个通过list(xxx)来进行创建,对字符串创建非常有效；

   ```
   list1 = ['h','e','l','l','o']
   print list1
   list2 = list('hello')
   print list2
   ```

2. 列表访问：1.使用index访问：`list[index]`

   ```
   list[0]
   ```

3. 更新列表：`list.append(xxx)` 只能追加一个对象

   ```
   list1.append(5)
   ```

4. 删除列表：

   - `del list[index]` 删除某一个;
   - `del list[index1:index2]` 删除一个区间【index1~index2】的数据；
   - `del list` 删除整个list列表，在内存中释放；
   - `del list[:]` 清空整个list数据 

   ```
   del list4[:] #清空列表内容 或者 del list4[0:len(list4)]
   print list4
   输出：[]
   ```

5. 列表脚本操作符

   - `len([1,2,3])`

   - `[1,2,3]+[4,5,6]`

     ```
     输出：[1,2,3,4,5,6]
     ```

   - `['Hi!']*4`  对string类型也可以 ：`'hello'*4`;`'2'*4`

     ```
     分别输出：
     ['Hi!', 'Hi!', 'Hi!', 'Hi!']
     hellohellohellohello
     2222
     ```

   - `3 in [1,2,3]` 输出`bool：True`

6. 多维数据读取:`list[0][0]`

   ```
   list[[1,2,3],[4,5],[6,[7,8]],[9]]
   print list[2][1][1]
   ```

7. 列表索引，切片`list[-2:]`

### 2.元组--Tuple ()

与列表类似，元组的元素不能修改； 变量名 = ()；只有一个值的元组要有一个逗号

1. 创建元组：

   ```
   tup1 = (1,2,'abc') #直接括起来
   tup2 = 'a','b','c',1  #不用括号直接创建元组
   #通过tuple() 函数把某种数据转换为元组
   tup3 = tuple('hello')
   tup4 = tuple([1,2,3])
   tup5 = tuple((4,5,6))
   ```

2. 访问元组：

   -   使用下表访问某一个元素`tup1[index]`；使用切片方式访问一个区间元素`tup1[index1:index2]`
   -   格式化输出用到的也是元组：

   ```
   print "小张今年%d岁，是个耿直%s"%(20,'boy')
   ```

3. 修改元组：元组内容不可以修改，但是可以元组组合 `tup1+tup2`;连接操作；

4. 删除元组：元组中的元素不允许删除，但可以用del语句删除整个元组；

   ```
   del tup1
   print tup1
   输出：NameError: name 'tup1' is not defined 
   ```

5. 元组运算符:

   - 迭代：

     ​	存在中文乱码问题及其解决python2：

     ```
     tup1 = ('duan','jin','张三','李四',1,2)
     print tup1  #输出会出现转码问题
     输出：
     	('duan', 'jin', '\xe5\xbc\xa0\xe4\xb8\x89', '\xe6\x9d\x8e\xe5\x9b\x9b', 1, 2)
     #解决办法
     #1.通过json自带方法
     import json
     print json.dumps(tup1).decode("unicode-escape")
     输出：
     	["duan", "jin", "张三", "李四", 1, 2]
     ```

     ​

   - 连接：+ 

     ```
     (1, 2, 3) + (4, 5, 6)  ---> (1, 2, 3, 4, 5, 6)
     ```

   - `len()`

   - `3 in (1, 2, 3)`判断是否存在一个元素

6. 元组的索引，截取 `tuple[:2],tuple[-3:],tuple[:-1]` 