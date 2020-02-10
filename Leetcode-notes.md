# Python key points:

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


# Leetcode notes

1. Two Sum
- **enumerate** to gain index and elements at the same time
- Unlike R, **remove, del, pop** will remove elements of the original list, so avoid using them when you do not want to change the original list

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
Q: why similar codes yield different running times?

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

937. Reorder Data in Log Files

994

572

819

1099

200

146

5

3

138

253

973

49

240

380

127

347

348

692

957

103

545














