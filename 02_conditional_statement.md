# Python Conditional Statements

Beginner-friendly Python notes covering conditional statements, decision-making, comparison operators, logical operators, nested conditions, and practical programs.

## 1. What are Conditional Statements?

**Definition:** Conditional statements are used to make decisions in a program. They execute different blocks of code depending on whether a given condition is True or False.

Python provides the following conditional statements:

- `if`
- `if-else`
- `if-elif-else`
- Nested if statements

## 2. The if Statement

**Definition:** The `if` statement executes a block of code only when the given condition is True.

**Syntax:**

```python
if condition:
    statement
```

**Example:**

```python
age = 20

if age >= 18:
    print("You are eligible to vote")
```

**Output:**

```text
You are eligible to vote
```

**Explanation:** Since the age is greater than or equal to 18, the condition is True and the statement is executed.

## 3. The if-else Statement

**Definition:** The `if-else` statement executes one block of code when the condition is True and another block when the condition is False.

**Syntax:**

```python
if condition:
    statement
else:
    statement
```

**Example:**

```python
number = 7

if number % 2 == 0:
    print("Even number")
else:
    print("Odd number")
```

**Output:**

```text
Odd number
```

**Explanation:** The modulus operator checks the remainder. Since 7 divided by 2 leaves a remainder of 1, the number is odd.

## 4. The if-elif-else Statement

**Definition:** The `elif` statement means "else if". It is used to check multiple conditions when the previous condition is False.

**Syntax:**

```python
if condition1:
    statement
elif condition2:
    statement
else:
    statement
```

**Example:**

```python
marks = 85

if marks >= 90:
    print("Grade A")
elif marks >= 75:
    print("Grade B")
elif marks >= 60:
    print("Grade C")
else:
    print("Grade D")
```

**Output:**

```text
Grade B
```

**Explanation:** Python checks the conditions from top to bottom. Since 85 is greater than or equal to 75, Grade B is displayed.

## 5. Nested if Statements

**Definition:** A nested if statement is an if statement placed inside another if statement. It is used when a decision depends on another condition.

**Syntax:**

```python
if condition1:
    if condition2:
        statement
```

**Example:**

```python
age = 20
has_id = True

if age >= 18:
    if has_id:
        print("Entry allowed")
    else:
        print("ID required")
else:
    print("Entry not allowed")
```

**Output:**

```text
Entry allowed
```

## 6. Comparison Operators

**Definition:** Comparison operators are used to compare two values. They return either True or False.

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal to | `5 == 5` |
| `!=` | Not equal to | `5 != 3` |
| `>` | Greater than | `10 > 5` |
| `<` | Less than | `3 < 8` |
| `>=` | Greater than or equal to | `5 >= 5` |
| `<=` | Less than or equal to | `4 <= 6` |

**Example:**

```python
a = 10
b = 5

print(a == b)
print(a != b)
print(a > b)
print(a < b)
```

**Output:**

```text
False
True
True
False
```

## 7. Logical Operators

**Definition:** Logical operators are used to combine multiple conditions or reverse a condition.

Python has three logical operators:

| Operator | Meaning |
|---|---|
| `and` | Returns True when both conditions are True |
| `or` | Returns True when at least one condition is True |
| `not` | Reverses the result of a condition |

**Example:**

```python
age = 20
has_id = True

print(age >= 18 and has_id)
print(age >= 18 or has_id)
print(not has_id)
```

**Output:**

```text
True
True
False
```

## 8. The Ternary Conditional Expression

**Definition:** A ternary conditional expression is a short way of writing an if-else statement in a single line.

**Syntax:**

```python
value_if_true if condition else value_if_false
```

**Example:**

```python
age = 20

result = "Adult" if age >= 18 else "Minor"

print(result)
```

**Output:**

```text
Adult
```

## 9. Basic Program: Check Positive, Negative or Zero

**Definition:** This program checks whether a number is positive, negative, or zero using conditional statements.

**Code:**

```python
number = -5

if number > 0:
    print("Positive number")
elif number < 0:
    print("Negative number")
else:
    print("Zero")
```

**Output:**

```text
Negative number
```

## 10. Basic Program: Find the Largest of Three Numbers

**Definition:** This program compares three numbers and displays the largest one.

**Code:**

```python
a = 10
b = 25
c = 15

if a >= b and a >= c:
    print("Largest:", a)
elif b >= a and b >= c:
    print("Largest:", b)
else:
    print("Largest:", c)
```

**Output:**

```text
Largest: 25
```

## 11. Basic Program: Check Leap Year

**Definition:** A leap year is a year that has 366 days instead of 365 days.

A year is a leap year if:
- It is divisible by 400, OR
- It is divisible by 4 but not divisible by 100.

**Code:**

```python
year = 2024

if year % 400 == 0:
    print("Leap year")
elif year % 4 == 0 and year % 100 != 0:
    print("Leap year")
else:
    print("Not a leap year")
```

**Output:**

```text
Leap year
```

## 12. Basic Program: Check Voting Eligibility

**Definition:** This program checks whether a person is eligible to vote based on their age.

**Code:**

```python
age = 19

if age >= 18:
    print("Eligible to vote")
else:
    print("Not eligible to vote")
```

**Output:**

```text
Eligible to vote
```

## 13. Basic Program: Calculate Grade Based on Marks

**Definition:** This program assigns a grade based on the marks obtained by a student.

**Code:**

```python
marks = 78

if marks >= 90:
    print("Grade A")
elif marks >= 75:
    print("Grade B")
elif marks >= 60:
    print("Grade C")
elif marks >= 40:
    print("Grade D")
else:
    print("Fail")
```

**Output:**

```text
Grade B
```

## 14. Basic Program: Check Divisibility by 5 and 11

**Definition:** This program checks whether a number is divisible by both 5 and 11.

**Code:**

```python
number = 55

if number % 5 == 0 and number % 11 == 0:
    print("Divisible by both 5 and 11")
else:
    print("Not divisible by both")
```

**Output:**

```text
Divisible by both 5 and 11
```

## Practice Questions

Try solving these questions yourself before checking other solutions.

1. Write a program to check whether a number is even or odd.
2. Write a program to check whether a person is eligible to vote.
3. Find the largest of two numbers using if-else.
4. Find the largest of three numbers using conditional statements.
5. Write a program to check whether a number is positive, negative, or zero.
6. Write a program to check whether a year is a leap year.
7. Create a grading system based on marks obtained by a student.
8. Write a program to check whether a number is divisible by both 3 and 5.
9. Write a program to check whether a character is a vowel or consonant.
10. Create a simple calculator using if-elif-else that performs addition, subtraction, multiplication, and division.
11. Write a program to check whether a person is eligible for a driving licence based on age.
12. Write a program to find whether a number is a three-digit number.

**End of Python Conditional Statements Notes.**
