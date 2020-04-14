# Leetcode notes

## Array:

11. Container With Most Water

15. 3Sum

238. Product of Array Except Self

## Dynamic Programming:

5.Longest Palindromic Substring

121. Best Time to Buy and Sell Stock

70. Climbing Stairs

## Math:

2. Add Two Numbers(Medium)

- how to recursively update the class:

```
out = res = ListNode(0)
#while updating num
res.next = ListNode(num)
res = res.next #每次把res链接到新的ListNode上，res会等于最后一个新的ListNode
#stop updating
return(out.next) #由于一开始让out = res，所以最后somehow return(out.next)就能循环整个ListNode的next的链条
```

9. Palindrome Number

## String

6. ZigZag Conversion(Median)

13. Roman to Integer

## Tree

96

104

## Hash Table

1. Two Sum
- **enumerate** to gain index and elements at the same time
- Unlike R, **remove, del, pop** will remove elements of the original list, so avoid using them when you do not want to change the original list

3. Longest Substring Without Repeating Characters

771.

## Depth-first Search:

104. Maximum Depth of Binary Tree:iteration 
- **None** is like NA in R,any number/string cannot be **None**.Use **if xx is not None** to determine

200

## Breadth-first Search:

101. Symmetric Tree
- consider different conditions
- for iteration, can use:

```
def cm(left,right):
   ....
   return cm(left1,right1) and cm(left2,right2)
```

200

279


## Binary Search:

33

167

## Greedy:

122

406

## Two Pointers:

344. Reverse String

3. Longest Substring Without Repeating Characters

## stack:

20. Valid Parentheses: stack: LIFO <-> queue: FIFO
- unlike R, logics are **True** or **False**
- consider conditions using if/elif

42.

## Backtracking:

17

22

## Design

146.

155.

## Sort

56.

147.

148.

## Bit Manipulation

136.

461.


## Sliding Window:

3. Longest Substring Without Repeating Characters
- for substring problem consider left and right points
- use maxlen to record the largest substring length 

76. Minimum Window Substring 

## Divide and Conquer:

53. Maximum Subarray: treat the previous array as a whole and compare its maximum value with the next

169. Majority Element

## Recursion:

698.

894.

938.

## Segment Tree

307. 

## Linked List:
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

## Others:
7. Reverse integer

54/59. Spiral matrix 

98. Validate Binary Search Tree(x)

165. Compare Version Numbers

289. Game of Life 

339. Nested List Weight Sum: iteration 
- should understand the functions defined to the object first

1010. Pairs of Songs With Total Durations Divisible by 60
- cannot use two for loops: time limits
- use space to reduce time

387. First Unique Character in a String
- new_list = [w for w in slist if c[w] == 1]
- special case:if n == 0:

412. Fizz Buzz

937. Reorder Data in Log Files

1190. Reverse Substrings Between Each Pair of Parentheses
- for FIFO stack, determine by ")" instead of "("
- "".join(out) to join list into string
