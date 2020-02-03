**Understand the problem first!!!**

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



random sampling with/without replacement:
``` 
import numpy as np
a = [1, 3, 5]
np.random.choice(a, size=10, replace=True)
