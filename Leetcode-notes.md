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
del list1[2]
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

3.列表(list), 多维数组(np.ndarray)和矩阵(np.matrix)的区别：

- list: list可以包含任意类型的对象，list不支持索引 ```a[1,1] -> a[1][1]```

- np.array: 所有元素有一个相同数据类型(dtype), 不过大小不是固定的。np.array对于大计算量的性能非常好, 所以list要做运算的时候一定要先转为array(np.array(a_list)).

- np.matrix: np.array的子类，只是二维的

4. 计算程序运行时间： 

```
start = time.clock()
myfunction()
end = time.clock()
print(end-start)
```

# Leetcode notes

1. Two Sum(1)
- **enumerate** to gain index and elements at the same time
- Unlike R, **remove, del, pop** will remove elements of the original list, so avoid using them when you do not want to change the original list

2. Valid Parentheses(20): stack: LIFO <-> queue: FIFO
- unlike R, logics are **True** or **False**
- consider conditions using if/elif

3. Nested List Weight Sum(339): iteration 
- should understand the functions defined to the object first

4. Maximum Depth of Binary Tree (104):iteration 
- **None** is like NA in R,any number/string cannot be **None**.Use **if xx is not None** to determine


5. 1010. Pairs of Songs With Total Durations Divisible by 60(1010)
- cannot use two for loops: time limits
- use space to reduce time

6. Game of Life (289)

7. Minimum Window Substring (76)

8. Spiral matrix (54/59)

9. Compare Version Numbers(165): need to speed up


