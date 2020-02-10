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

# Leetcode notes

1. Two Sum
- **enumerate** to gain index and elements at the same time
- Unlike R, **remove, del, pop** will remove elements of the original list, so avoid using them when you do not want to change the original list

20. Valid Parentheses: stack: LIFO <-> queue: FIFO
- unlike R, logics are **True** or **False**
- consider conditions using if/elif

54/59. Spiral matrix 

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


136
581
206
437
234
283
155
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

617
53. Maximum Subarray: treat the previous array as a whole and compare its maximum value with the next
104
169
141
226
160
198
448
543
70. Climbing Stairs
121








