#  Experiment 7: Loops and Basic Programs in Python

##  Aim

To study and implement iterative control structures, conditional statements, and basic numerical and string operations using Python programming.

---

## Theory

Python provides control flow mechanisms such as `while` loops, `if-elif-else` conditional statements, and loop control statements
(`break`, `continue`) to solve computational problems efficiently.

Loops allow repeated execution of a block of code based on a condition, while conditional statements enable decision-making. 
Using these constructs, various numerical and string-based problems such as factorial calculation, Fibonacci series generation, 
palindrome checking, digit counting, and linear search can be implemented systematically.

---

# Algorithms

---

##  Print Numbers from 1 to 5

1. Start  
2. Initialize `i = 1`  
3. While `i ≤ 5`, print `i`  
4. Increment `i`  
5. Stop  

---

##  Print Numbers from 1 to N

1. Start  
2. Input `n`  
3. Initialize `i = 1`  
4. While `i ≤ n`, print `i`  
5. Increment `i`  
6. Stop  

---

##  Factorial of a Number

1. Start  
2. Input `n`  
3. Initialize `fact = 1`  
4. While `n > 0`  
5. Multiply `fact = fact × n`  
6. Decrement `n`  
7. Print factorial  
8. Stop  

---

##  Fibonacci Series (Fixed Terms)

1. Start  
2. Input number of terms `n`  
3. Initialize `a = 0`, `b = 1`  
4. Repeat `n` times  
5. Print `a`  
6. Compute `c = a + b`  
7. Update `a = b`, `b = c`  
8. Stop  

---

##  Reverse a Number

1. Start  
2. Input number  
3. Initialize `rev = 0`  
4. While number > 0  
5. Extract last digit using `% 10`  
6. Update `rev = rev × 10 + digit`  
7. Remove last digit using `// 10`  
8. Print reversed number  
9. Stop  

---

##  Palindrome Number

1. Start  
2. Input number  
3. Store original number  
4. Reverse the number  
5. Compare reversed with original  
6. If equal → Palindrome  
7. Else → Not palindrome  
8. Stop  

---

## Palindrome String (Manual Method)

1. Start  
2. Input string  
3. Set `i = 0`, `j = length - 1`  
4. While `i < j`  
5. Compare characters at positions `i` and `j`  
6. If mismatch → Not palindrome  
7. Increment `i`, decrement `j`  
8. If all match → Palindrome  
9. Stop  

---

##  Palindrome Using Slicing

1. Start  
2. Input string  
3. Reverse string using slicing `[::-1]`  
4. Compare original and reversed  
5. Display result  
6. Stop  

---

##  Count Number of Digits

1. Start  
2. Input number  
3. Initialize `count = 0`  
4. While number > 0  
5. Increment `count`  
6. Divide number by 10  
7. Print `count`  
8. Stop  

---

## Demonstration of Break Statement

1. Start  
2. Initialize `i = 1`  
3. While `i ≤ 5`  
4. Print `i`  
5. If `i == 3`, break loop  
6. Increment `i`  
7. Stop  

---

##  Linear Search in List

1. Start  
2. Define list elements  
3. Input search key  
4. Traverse list sequentially  
5. If key matches element → Display position  
6. If not found → Display message  
7. Stop  

---

##  Print Odd Numbers Using Continue

1. Start  
2. Initialize `i = 1`  
3. While `i ≤ 10`  
4. If number is even → continue  
5. Print odd number  
6. Increment `i`  
7. Stop  

---

## Conclusion

The experiment successfully demonstrated the implementation of loops, conditional statements, and control flow mechanisms in Python. 
Various numerical and string-based problems were solved using structured algorithms. The outputs verified the correctness of the logic and 
strengthened understanding of iterative programming concepts in Python.
