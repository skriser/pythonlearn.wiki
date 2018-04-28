

# Day4Python循环

程序一般是顺序执行，`if else` 也是顺序执行的；而循环(cycle)是控制程序执行流程的

Python循环**只有两种**：`while ， for`

```
# while 循环
count = 0
while count < 10:
    print "the count is ", count
    count += 1
print '循环结束'
```

`while....else`满足执行里面的，不满足执行`else`语句块

for循环在迭代读取方面很好用：

```
for item in iterable:
	do something 
```

例子：for循环只要两句，while循环却要四句

```
# 遍历字符串
a = 'python'
print a[0:2]
# 使用while遍历a
i = 0
while i < len(a):
    print a[i]
    i += 1
#使用range()判断是不是在范围
k = 0
while k in range(len(a)):
    print a[k]
    k += 1
# 使用for循环遍历a
for i in a:
    print i
#使用下表读取：
for i in range(len(a)):
    print a[i]
```

### zip()

同时操作两个列表zip()函数：里面参数是可迭代的对象:

如果各个迭代器的元素个数不一致，则按照最小的返回

```
list1 = ['hello', 'world', 'yes']
list2 = [1, 2, 3]
print zip(list1, list2)
print zip(list2, list1)
输出：
[('hello', 1), ('world', 2), ('yes', 3)]
[(1, 'hello'), (2, 'world'), (3, 'yes')]
```

不一致情况：

```
list1中去掉一个元素
list1 = ['hello', 'world']
list2 = [1, 2, 3]
print zip(list1, list2)
print zip(list2, list1)
输出：
[('hello', 1), ('world', 2)]
[(1, 'hello'), (2, 'world')]
```

在字典中的情况：

```
list1 = (1, 2, 3)
dict1 = {'num1': 'one', 'num2': 'two', 'num1': 'three'}
# .keys() 获取字典中所有的键值 .values()获取字典中所有的值
print dict1.keys()
print dict1.values()
print zip(list1, dict1)

list2 = [1, 2]
# append 操作是无返回值的，所以打印是None
print list2.append(3)
```

zip()反向操作，把组合的数在反转成原来的列表形式：

```
# 反向操作 zip(*xxx)
num1 = [2, 4, 6, 8]
num2 = [1, 3, 5, 7]
result = zip(num1, num2)
print result
result.append((10, 19))
print result
print zip(* result)
#输出结果：
[(2, 1), (4, 3), (6, 5), (8, 7)]
[(2, 1), (4, 3), (6, 5), (8, 7), (10, 19)]
[(2, 4, 6, 8, 10), (1, 3, 5, 7, 19)]
```



装模块![1524897771627](C:\Users\DELL\AppData\Local\Temp\1524897771627.png)