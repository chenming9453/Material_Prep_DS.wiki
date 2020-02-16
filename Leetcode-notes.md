# Python key points:

## string:

```
# index
b = "Hello, World!"
print(len(b))
print(b[2:5])

# functions:
a = "Hello, World!"
print(a.replace("H", "J"))

txt = "The rain in Spain stays mainly in the plain"
x = "ain" in txt
print(x)

a.strip() #removes any whitespace from the beginning or the end
a.lower()
a.upper()

print(a.split(",")) # returns ['Hello', ' World!'] split the string and return a list

mixList = ["This" , "is", "a", "sample", 44, 55, 66, "program"] #This_is_a_sample_44_55_66_program
fullStr = '_'.join([str(elem) for elem in mixList ])

# format:
quantity = 3
itemno = 567
price = 49.95
myorder = "I want {} pieces of item {} for {} dollars."
print(myorder.format(quantity, itemno, price))

a = "Hello"
b = "World"
c = a + " " + b
print(c)

```

## list:

```
#create list
list1 = ['Google', 'Runoob', 1997, 2000]
list2 = [1, 2, 3, 4, 5, 6, 7 ]
['Hi'] * 4
[1,2,3]+[4,5,6]
list3 = list2.copy()
list1.insert(3,'Baidu')
list3.extend(list1)
list3.append('Huawei') 

#index and modify
3 in list2
list2[2:]
list2[-2]
list1[1]='apple'
list1.index('Google')
list1.reverse() 
#delete
del list[0:2]
list1.remove('1997')
list1.pop(2)

#sort
def takeSecond(elem):
    return elem[1]
random = [(2, 2), (3, 4), (4, 1), (1, 3)]
random.sort(key=takeSecond)

sorted("This is a test string from Andrew".split(), key=str.lower)

student_tuples = [('john', 'A', 15),('jane', 'B', 12),('dave', 'B', 10),]
sorted(student_tuples, key=lambda x:x[2])
```

## dictionary:

```
#create dictionary 
dict = {'Alice': '2341', 'Beth': '9102', 'Cecil': '3258'} 
dict2 = dict.fromkeys(('name','age','sex'), 10) 
dict3 = dict2.copy() #copy

#indexing and modify
dict['Alice']
dict.get['Alice']
dict.setdefault('Cm',None) #if 'Cm' exist, return the value, otherwise add 'Cm':None to the dict
'Alice' in dict #return True or False
dict['Alice'] = '1994' #add or modify
dict.update({'Sex':'female'}) #add
del dict['Alice'] #delete Alice
dict.pop('Alice') #delete Alice
dict.popitem() #delete the last item

# Traverse 
print(list(dict.keys())) #tranform all keys into a list
print(list(dict.values())) # tranform all values into a list
for i in dict.items():
    print(i)
```

## numpy

```
import numpy as np
import pandas as pd
array = np.array([[1,2,3],[2,3,4]])
print(array.ndim) #2
print(array.shape) #3,4
print(array.size) #6

a = np.zeros((3,4))
a = np.ones((3,4),dtype = np.int16)
b = np.arange(10,16,1).reshape((2,3)) #step = 1, 10 to 15
c = np.linspace(10,16,6).reshape((2,3)) #len = 6, 10 to 16
ran = np.random.random((2,4))

print(b+c) #item by item
print(b[b<12])
print(b*c)
print(np.dot(b,c.T)) # 2*3 * (2*3)'
print(np.sum(ran,axis=1),np.min(ran),np.max(ran)) # row: axis = 0 col: axis = 1
print(np.cumsum(ran)) #sum from 0 to i
print(np.diff(ran)) #i - j
print(np.argmin(b)) # index of the min /np.argmax, np.average, np.median
print(np.sort(ran))
print(np.clip(a,11,15)) #a[a<11] = 11, a[a>15] =15

#index:
A = np.arange(3,15)
print(A[3]) # 6
B = np.arange(3,15).reshape((3,4))
print(B[2]) # [11,12,13,14]
print(B[1][1],B[1,1],B[1,1:3])
for row in B:
    print(row)
for col in B.T:
    print(col)

print(A.flattern()) #transform everything to 1 row array
for item in A.flat:
    print(item)

#combine:
A = np.array([1,1,1])
B = np.array([2,2,2])
np.vstack((A,B)) #rbind
np.hstack((A,B)) #cbind
print(A.shape,A[np.newaxis,:].shape,A[:,np.newaxis].shape) #(3,) (1,3) (3,1)
C = np.concatenate((A,B,B,A),axis = 0)
A = np.array([1,1,1])[:,np.newaxis]
B = np.array([2,2,2])[:,np.newaxis]
D = np.concatenate((A,B,B,A),axis = 1)

#split
A = np.arange(12).reshape((3,4))
np.split(A,2,axis = 1) #3*2 3*2

#copy & deep copy: using "=" to assign value will link the original var to the new var!
a = np.arange(4).reshape((2,2))
b = a.copy()
a[1,1] = 5 #change a won't change b anymore
```

## pandas(Series & DataFrame)
```
s = pd.Series([1,2,3,44,1]) #index and value
df = pd.DataFrame({'A':1.,
                   'B': pd.Timestamp('20130102'),
                   'C': np.array([3]*4,dtype = 'int32'),
                   'D': pd.Categorical(["test","train","test","train"])})

df.dtypes
df.index
df.columns
df.values
df.describe()
df.T
df.sort_index(axis=1,ascending  = True) #sort by index
df.sort_values(by='D')

#index:  df.A  df['A'] df[0:3] df['20130102':'20130104']
dates = pd.date_range('20130101', periods=6)
df = pd.DataFrame(np.arange(24).reshape((6,4)),index=dates, columns=['A','B','C','D'])
df.loc[:,['A','B']] #choose A,B columns
df.iloc[[1,3,5],1:3] #index by location
df.ix[:3,['A','C']] #index by tag and location, commonly use this one
df[df.A>8] #similar to R

#assign values
df.ix[3,'A'] = 15
df.B[df.A>8] = 0
df['F'] = np.nan
df['E'] = pd.Series([1,2,3,4,5,6], index=pd.date_range('20130101',periods=6))

#deal with NaN
df.dropna(axis=0,how = 'any') #remove any rows with NaN. 'all': remove only all items are NaNs
df.fillna(value=0)
np.any(df.isnull()) == True

# in & out
data = pd.read_csv('student.csv')
print(data)
data.to_csv('student.csv')

#concat & merge
df1 = pd.DataFrame(np.ones((3,4))*0, columns=['a','b','c','d'])
df2 = pd.DataFrame(np.ones((3,4))*1, columns=['a','b','c','d'])
df3 = pd.DataFrame(np.ones((3,4))*2, columns=['a','b','c','d'])
res = pd.concat([df1,df2,df3],axis=0,ignore_index=True)

df1 = pd.DataFrame(np.ones((3,4))*0, columns=['a','b','c','d'], index=[1,2,3])
df2 = pd.DataFrame(np.ones((3,4))*1, columns=['b','c','d','e'], index=[2,3,4])
res = pd.concat([df1, df2], axis=0, join='outer') #join = 'inner'
res = pd.concat([df1, df2], axis=1, join_axes = [df1.index])
res = df1.append([df2,df3],ignore_index = True) #append only to rows


left = pd.DataFrame({'key1': ['K0', 'K0', 'K1', 'K2'],
                      'key2': ['K0', 'K1', 'K0', 'K1'],
                      'A': ['A0', 'A1', 'A2', 'A3'],
                      'B': ['B0', 'B1', 'B2', 'B3']},
                      index = ['1','2','3','4'])
right = pd.DataFrame({'key1': ['K0', 'K1', 'K1', 'K2'],
                       'key2': ['K0', 'K0', 'K0', 'K0'],
                       'C': ['C0', 'C1', 'C2', 'C3'],
                       'D': ['D0', 'D1', 'D2', 'D3']},
                        index = ['1','2','3','4'])
pd.merge(left, right, on=['key1', 'key2'], how='inner') # outer, left ,right
df1 = pd.DataFrame({'col1':[0,1], 'col_left':['a','b']})
df2 = pd.DataFrame({'col1':[1,2,2],'col_right':[2,2,2]})
pd.merge(df1, df2, on='col1', how='outer', indicator='indicator_column') #create indicator_column to record merge way
pd.merge(left, right, left_index=True, right_index=True, how='outer') #merge according to index

boys = pd.DataFrame({'k': ['K0', 'K1', 'K2'], 'age': [1, 2, 3]})
girls = pd.DataFrame({'k': ['K0', 'K0', 'K3'], 'age': [4, 5, 6]})
pd.merge(boys, girls, on='k', suffixes=['_boy', '_girl'], how='inner') #add suffixes to avoid overlapping
```

## plot
```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
data = pd.Series(np.random.randn(1000),index=np.arange(1000))
data.cumsum()
data.plot()
plt.show()
```

## Key Points

1. random sampling with/without replacement:
```
import numpy as np
a = [1, 3, 5]
np.random.choice(a, size=10, replace=True)
```

2. better way to created 2D list:
```
rows, cols = 5, 5
arr = [[0 for i in range(cols)] for j in range(rows)] 
```

3. 计算程序运行时间： 

```
start = time.clock()
myfunction()
end = time.clock()
print(end-start)
```

4. map: similar to apply in R

```
>>>def square(x) :           
      return x ** 2
>>> map(square, [1,2,3,4,5])   
[1, 4, 9, 16, 25]
>>> list(map(lambda x: x ** 2, [1, 2, 3, 4, 5])) #have to add list to map in Python 3
[1, 4, 9, 16, 25]
```

5. table and count

```
from collections import Counter

>>> c = Counter('abcasd')
>>> c
Counter({'a': 2, 'c': 1, 'b': 1, 's': 1, 'd': 1})
>>> c2 = Counter(c)
>>> c2
Counter({'a': 2, 'c': 1, 'b': 1, 's': 1, 'd': 1})

>>> c = Counter(['apple', 'pear'])
>>> c['orange']
0

# elements() 按照counter的计数，重复返回元素
>>> c = Counter(a=4, b=2, c=0, d=-2)
>>> list(c.elements())
['a', 'a', 'a', 'a', 'b', 'b']
 
# most_common(n) 按照counter的计数，按照降序，返回前n项组成的list; n忽略时返回全部
>>> Counter('abracadabra').most_common(3)
[('a', 5), ('r', 2), ('b', 2)]
 
# subtract([iterable-or-mapping]) counter按照相应的元素，计数相减
>>> c = Counter(a=4, b=2, c=0, d=-2)
>>> d = Counter(a=1, b=2, c=3, d=4)
>>> c.subtract(d)
>>> c
Counter({'a': 3, 'b': 0, 'c': -3, 'd': -6})
 
# update([iterable-or-mapping]) 不同于字典的update方法，这里更新counter时，相同的key的value值相加而不是覆盖
# 实例化 Counter 时， 实际也是调用这个方法
 
 
# Counter 间的数学集合操作
>>> c = Counter(a=3, b=1, c=5)
>>> d = Counter(a=1, b=2, d=4)
>>> c + d                       # counter相加, 相同的key的value相加
Counter({'c': 5, 'a': 4, 'd': 4, 'b': 3})
>>> c - d                       # counter相减, 相同的key的value相减，只保留正值得value
Counter({'c': 5, 'a': 2})
>>> c & d                       # 交集:  取两者都有的key,value取小的那一个
Counter({'a': 1, 'b': 1})
>>> c | d                       # 并集:  汇聚所有的key, key相同的情况下，取大的value
Counter({'c': 5, 'd': 4, 'a': 3, 'b': 2})
常见做法:
sum(c.values())                 # 继承自字典的.values()方法返回values的列表，再求和
c.clear()                       # 继承自字典的.clear()方法，清空counter
list(c)                         # 返回key组成的list
set(c)                          # 返回key组成的set
dict(c)                         # 转化成字典
c.items()                       # 转化成(元素，计数值)组成的列表
Counter(dict(list_of_pairs))    # 从(元素，计数值)组成的列表转化成Counter
c.most_common()[:-n-1:-1]       # 最小n个计数的(元素，计数值)组成的列表
c += Counter()                  # 利用counter的相加来去除负值和0的值

```

6. Faster!!!

 - avoid using ```for i in range(len(bag))```, use ```for i in bag``` or ```for index,element in enumerate(bag)```.

 - exchange a and b: a,b = b,a

 - reverse traverse list: ```for elem in bag[::-1]```

 - use list comprehensions: 
```
Ex1:
flattened = []
for row in matrix:
    for n in row:
        flattened.append(n)

flattened = [n for row in matrix for n in row]

Ex2:
doubled_odds = []
for n in numbers:
    if n % 2 == 1:
        doubled_odds.append(n * 2)

doubled_odds = [n * 2 for n in numbers if n % 2 == 1]
```

 - use generator: generator表达式的语法类似于python的list comprehension，只是方括号被替换为了圆括号而已。list comprehension和generator表达式的主要区别在于，前者产生全部的list，后者每次仅产生一项，仅在接到请求的时候才会产生输出。因此，generator表达式比list comprehension更加节省内存。如果一个函数至少包含一个yield声明(当然它也可以包含其他yield或return)，那么它就是一个generator。yield和return都会让函数返回一些东西，区别在于，return声明彻底结束一个函数，而yield声明是暂停函数，保存它的所有状态，并且后续被调用后会继续执行。 generator函数被调用的时候，会返回一个iterator对象，但是函数并不会立即开始执行。__iter__()和__next__()方法被自动实现，所以可以使用next()函数对返回的此iterator对象进行迭代。一旦一个generator 执行到yield语句，generator函数暂停，程序控制流被转移到调用方。在对generator的连续调用之间，generator的本地变量和状态会被保存。最终，generator函数终止，再调用generator会引发StopIteration异常。

```
Ex1:
>>> my_list = [1, 3, 6, 10]  
>>> a = (x**2 for x in my_list)  
>>> print(a)
<generator object <genexpr> at 0x1103f8150>
>>> print(next(a))
1
>>> print(next(a))
9
>>> print(next(a))
36
>>> print(next(a))
100
>>> print(next(a))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
StopIteration

Ex2:
>>> list=[1,2,3,4]
>>> it = iter(list)
>>> print(it)
<list_iterator object at 0x1103ff0f0>
>>> print(next(it))
1
>>> print(next(it))
2
>>> print(next(it))
3
>>> print(next(it))
4

Ex3:
>>> def PowTwoGen(max = 0):  
        n = 0  
        while n < max:  
            yield 2 ** n  
            n += 1  
>>> x = PowTwoGen(10)
>>> x
<generator object PowTwoGen at 0x1103f8258>
>>> next(x)
1
>>> next(x)
2
>>> next(x)
4
```


# Leetcode notes

1. Two Sum
- **enumerate** to gain index and elements at the same time
- Unlike R, **remove, del, pop** will remove elements of the original list, so avoid using them when you do not want to change the original list

2. Add Two Numbers(Medium)
- how to recursively update the class:

```
out = res = ListNode(0)
#while updating num
res.next = ListNode(num)
res = res.next #每次把res链接到新的ListNode上，res会等于最后一个新的ListNode
#stop updating
return(out.next) #由于一开始让out = res，所以最后somehow out就能保存整个ListNode的链条
```


7. Reverse integer

20. Valid Parentheses: stack: LIFO <-> queue: FIFO
- unlike R, logics are **True** or **False**
- consider conditions using if/elif

21. Merge Two Sorted Lists
keypoint: add self before the function when using iteration within the function
```
class Solution:
    def mergeTwoLists(self, l1, l2):
        ...
            l1.next = self.mergeTwoLists(l1.next, l2)
            return l1
         ...
```

53. Maximum Subarray: treat the previous array as a whole and compare its maximum value with the next

54/59. Spiral matrix 

70. Climbing Stairs

76. Minimum Window Substring 

98. Validate Binary Search Tree(x)

101. Symmetric Tree
- consider different conditions
- for iteration, can use:
```
def cm(left,right):
   ....
   return cm(left1,right1) and cm(left2,right2)
```

104. Maximum Depth of Binary Tree:iteration 
- **None** is like NA in R,any number/string cannot be **None**.Use **if xx is not None** to determine

165. Compare Version Numbers

289. Game of Life 

339. Nested List Weight Sum: iteration 
- should understand the functions defined to the object first

1010. Pairs of Songs With Total Durations Divisible by 60
- cannot use two for loops: time limits
- use space to reduce time

121. Best Time to Buy and Sell Stock

937. Reorder Data in Log Files

1190. Reverse Substrings Between Each Pair of Parentheses
- for FIFO stack, determine by ")" instead of "("
- "".join(out) to join list into string
