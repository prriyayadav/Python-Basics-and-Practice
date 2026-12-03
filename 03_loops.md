# Python Loops

Python notes covering loops, iteration, for loops, while loops, range(), break, continue, pass, nested loops, and practical programming examples.

## 1. What are Loops?

**Definition:** Loops are used to execute a block of code repeatedly as long as a specified condition is satisfied or until all items in a sequence have been processed.

Python provides two main types of loops:

- `for` loop
- `while` loop

## 2. The for Loop

**Definition:** A `for` loop is used to iterate over a sequence such as a list, tuple, string, or range of numbers.

**Syntax:**

```python
for variable in sequence:
    statement
```

**Example:**

```python
for i in range(5):
    print(i)
```

**Output:**

```text
0
1
2
3
4
```

**Explanation:** The loop executes five times, starting from 0 and ending at 4.

## 3. The range() Function

**Definition:** The `range()` function generates a sequence of numbers. It is commonly used with for loops.

It accepts three arguments:

- Start: The starting number (default is 0).
- Stop: The ending limit (excluded from the sequence).
- Step: The difference between numbers (default is 1).

**Syntax:**

```python
range(start, stop, step)
```

**Example 1: Using range() with one argument**

```python
for i in range(5):
    print(i)
```

**Output:**

```text
0
1
2
3
4
```

**Example 2: Using range() with two arguments**

```python
for i in range(2, 7):
    print(i)
```

**Output:**

```text
2
3
4
5
6
```

**Example 3: Using range() with three arguments**

```python
for i in range(1, 10, 2):
    print(i)
```

**Output:**

```text
1
3
5
7
9
```

## 4. The while Loop

**Definition:** A `while` loop repeatedly executes a block of code as long as its condition remains True.

**Syntax:**

```python
while condition:
    statement
```

**Example:**

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

**Output:**

```text
1
2
3
4
5
```

**Explanation:** The loop continues while count is less than or equal to 5. The value increases by 1 after every iteration.

## 5. Difference Between for Loop and while Loop

| for Loop | while Loop |
|---|---|
| Used to iterate over a sequence. | Used to repeat code while a condition is True. |
| Commonly used when the number of iterations is known or a sequence is available. | Commonly used when the number of iterations depends on a condition. |
| Automatically moves to the next item. | Requires condition updates when necessary. |

## 6. The break Statement

**Definition:** The `break` statement immediately terminates the loop, even if the loop condition is still True.

**Example:**

```python
for i in range(1, 6):
    if i == 4:
        break
    print(i)
```

**Output:**

```text
1
2
3
```

**Explanation:** When i becomes 4, the break statement terminates the loop.

## 7. The continue Statement

**Definition:** The `continue` statement skips the current iteration and moves to the next iteration of the loop.

**Example:**

```python
for i in range(1, 6):
    if i == 3:
        continue
    print(i)
```

**Output:**

```text
1
2
4
5
```

**Explanation:** When i becomes 3, that iteration is skipped, and the loop continues with the next value.

## 8. The pass Statement

**Definition:** The `pass` statement is a null statement. It does nothing when executed and is used as a placeholder when a statement is syntactically required.

**Example:**

```python
for i in range(1, 6):
    if i == 3:
        pass
    print(i)
```

**Output:**

```text
1
2
3
4
5
```

**Explanation:** Unlike break and continue, pass does not terminate or skip an iteration. It simply does nothing.

## 9. Nested Loops

**Definition:** A nested loop is a loop placed inside another loop. The inner loop executes completely for every iteration of the outer loop.

**Syntax:**

```python
for i in range(outer_range):
    for j in range(inner_range):
        statement
```

**Example:**

```python
for i in range(1, 4):
    for j in range(1, 3):
        print(i, j)
```

**Output:**

```text
1 1
1 2
2 1
2 2
3 1
3 2
```

**Explanation:** For every iteration of the outer loop, the inner loop runs twice.

## 10. Basic Program: Print Multiplication Table

**Definition:** This program displays the multiplication table of a given number using a for loop.

**Code:**

```python
number = 5

for i in range(1, 11):
    print(number, "x", i, "=", number * i)
```

**Output:**

```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

## 11. Basic Program: Calculate Sum of First N Natural Numbers

**Definition:** This program calculates the sum of the first N natural numbers using a loop.

**Code:**

```python
n = 10
total = 0

for i in range(1, n + 1):
    total += i

print("Sum:", total)
```

**Output:**

```text
Sum: 55
```

## 12. Basic Program: Calculate Factorial of a Number

**Definition:** The factorial of a non-negative integer is the product of all positive integers from 1 up to that number. The factorial of 0 is 1.

**Code:**

```python
number = 5
factorial = 1

for i in range(1, number + 1):
    factorial *= i

print("Factorial:", factorial)
```

**Output:**

```text
Factorial: 120
```

## 13. Basic Program: Check Prime Number

**Definition:** A prime number is a natural number greater than 1 that has exactly two factors: 1 and itself.

**Code:**

```python
number = 7
is_prime = True

if number <= 1:
    is_prime = False
else:
    for i in range(2, number):
        if number % i == 0:
            is_prime = False
            break

if is_prime:
    print("Prime number")
else:
    print("Not a prime number")
```

**Output:**

```text
Prime number
```

## 14. Basic Program: Print Fibonacci Series

**Definition:** The Fibonacci series is a sequence in which each number is the sum of the two preceding numbers. It starts with 0 and 1.

**Code:**

```python
n = 10

a = 0
b = 1

for i in range(n):
    print(a, end=" ")
    a, b = b, a + b
```

**Output:**

```text
0 1 1 2 3 5 8 13 21 34
```

## 15. Basic Program: Reverse a Number

**Definition:** This program reverses the digits of a given number using a while loop.

**Code:**

```python
number = 12345
reverse = 0

while number > 0:
    digit = number % 10
    reverse = reverse * 10 + digit
    number = number // 10

print("Reversed number:", reverse)
```

**Output:**

```text
Reversed number: 54321
```

## 16. Basic Program: Check Palindrome Number

**Definition:** A palindrome number is a number that remains the same when its digits are reversed.

**Code:**

```python
number = 121
original = number
reverse = 0

while number > 0:
    digit = number % 10
    reverse = reverse * 10 + digit
    number = number // 10

if original == reverse:
    print("Palindrome number")
else:
    print("Not a palindrome number")
```

**Output:**

```text
Palindrome number
```

## 17. Basic Program: Print Star Pattern

**Definition:** A star pattern uses loops to display symbols in a specific arrangement. Nested loops are commonly used for creating patterns.

**Code:**

```python
for i in range(1, 6):
    for j in range(i):
        print("*", end=" ")
    print()
```

**Output:**

```text
*
* *
* * *
* * * *
* * * * *
```

## Practice Questions

Try solving these questions yourself before checking other solutions.

1. Print numbers from 1 to 100 using a for loop.
2. Print all even numbers between 1 and 50.
3. Print all odd numbers between 1 and 100.
4. Calculate the sum of the first N natural numbers.
5. Write a program to display the multiplication table of a number.
6. Calculate the factorial of a number.
7. Check whether a number is prime or not.
8. Print the Fibonacci series up to N terms.
9. Reverse a given number using a while loop.
10. Check whether a number is a palindrome.
11. Count the number of digits in a given number.
12. Calculate the sum of digits of a number.
13. Print a square star pattern using nested loops.
14. Print a right-angled triangle star pattern.
15. Print numbers from 1 to 10, skipping number 5 using continue.
16. Write a program that stops a loop when it reaches 7 using break.
17. Print all prime numbers between 1 and 100.
18. Write a program to find the greatest common divisor (GCD) of two numbers using a loop.

**End of Python Loops Notes.**
