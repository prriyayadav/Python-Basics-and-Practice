# Python Functions

Python notes covering function definition, calling functions, parameters, arguments, return statements, default arguments, keyword arguments, variable-length arguments, scope, lambda functions, recursion, and practical programs.

## 1. What is a Function?

**Definition:** A function is a reusable block of code that performs a specific task. It runs when it is called.

Functions help us:
- Reuse code.
- Avoid repetition.
- Organise programs.
- Make code easier to understand and maintain.

**Example:**

```python
def greet():
    print("Hello, welcome to Python!")

greet()
```

**Output:**
```text
Hello, welcome to Python!
```

**Explanation:**
- `def` is the keyword used to define a function.
- `greet` is the function name.
- `()` contains parameters, if any.
- The indented code is the function body.
- `greet()` calls the function.

## 2. Function Syntax

**Syntax:**

```python
def function_name(parameters):
    # Function body
    statements
```

To execute the function:

```python
function_name(arguments)
```

**Example:**

```python
def display_message():
    print("Learning Python is fun!")

display_message()
```

**Output:**
```text
Learning Python is fun!
```

## 3. Parameters and Arguments

**Definition:** Parameters are variables written inside the function definition. Arguments are the actual values passed to the function when it is called.

**Example:**

```python
def greet(name):       # name is a parameter
    print("Hello", name)

greet("Priya")         # "Priya" is an argument
```

**Output:**
```text
Hello Priya
```

A function can accept multiple parameters.

```python
def student(name, age):
    print("Name:", name)
    print("Age:", age)

student("Priya", 20)
```

**Output:**
```text
Name: Priya
Age: 20
```

## 4. Return Statement

**Definition:** The `return` statement sends a result back from a function to the place where it was called.

**Example:**

```python
def add(a, b):
    return a + b

result = add(10, 20)

print("Sum:", result)
```

**Output:**
```text
Sum: 30
```

**Important points:**
- `return` sends a value back to the caller.
- A returned value can be stored in a variable.
- A function stops executing when it reaches `return`.
- If a function has no explicit return statement, it returns `None`.

**Difference between print() and return:**

| print() | return |
|---|---|
| Displays information on the screen. | Sends a value back to the caller. |
| Mainly used for output. | Used to produce a result that can be reused. |
| Does not automatically provide a result to the calling code. | Provides a result that can be stored or processed. |

## 5. Types of Function Arguments

Python supports different ways of passing arguments to functions.

### A. Positional Arguments

**Definition:** Values are passed according to the position of parameters.

```python
def student(name, age):
    print(name, age)

student("Priya", 20)
```

**Output:**
```text
Priya 20
```

### B. Keyword Arguments

**Definition:** Values are passed by specifying the parameter names.

```python
def student(name, age):
    print("Name:", name)
    print("Age:", age)

student(age=20, name="Priya")
```

**Output:**
```text
Name: Priya
Age: 20
```

### C. Default Arguments

**Definition:** A default argument has a predefined value that is used when no value is supplied for that parameter.

```python
def greet(name="Student"):
    print("Hello", name)

greet()
greet("Priya")
```

**Output:**
```text
Hello Student
Hello Priya
```

**Important:** Parameters with default values should generally be placed after parameters without default values.

### D. Variable-Length Arguments (*args)

**Definition:** `*args` allows a function to accept any number of positional arguments. Python collects them into a tuple.

```python
def add_numbers(*args):
    total = 0

    for num in args:
        total += num

    return total

print(add_numbers(10, 20))
print(add_numbers(10, 20, 30, 40))
```

**Output:**
```text
30
100
```

### E. Variable-Length Keyword Arguments (**kwargs)

**Definition:** `**kwargs` allows a function to accept any number of keyword arguments. Python collects them into a dictionary.

```python
def student_details(**kwargs):
    for key, value in kwargs.items():
        print(key, ":", value)

student_details(name="Priya", age=20, course="BCA")
```

**Output:**
```text
name : Priya
age : 20
course : BCA
```

## 6. Scope of Variables

**Definition:** Scope determines where a variable can be accessed in a program.

Python mainly has two commonly discussed scopes:

### A. Local Variable

A variable created inside a function is called a local variable. It is normally accessible only inside that function.

```python
def display():
    message = "Hello Python"
    print(message)

display()
```

**Output:**
```text
Hello Python
```

### B. Global Variable

A variable created outside a function is called a global variable. It can be accessed inside functions.

```python
name = "Priya"

def display():
    print(name)

display()
print(name)
```

**Output:**
```text
Priya
Priya
```

### Using the global Keyword

The `global` keyword allows a function to reassign a global variable.

```python
count = 10

def update():
    global count
    count = 20

update()

print(count)
```

**Output:**
```text
20
```

**Note:** Use global variables carefully. Passing values through function parameters and returning results is often easier to maintain.

## 7. Lambda Functions

**Definition:** A lambda function is a small anonymous function written using the `lambda` keyword. It can contain only one expression.

**Syntax:**

```python
lambda arguments: expression
```

**Example:**

```python
square = lambda x: x * x

print(square(5))
```

**Output:**
```text
25
```

**Example with two arguments:**

```python
add = lambda a, b: a + b

print(add(10, 20))
```

**Output:**
```text
30
```

**Lambda with sorted():**

```python
students = [("Amit", 80), ("Priya", 95), ("Riya", 85)]

students.sort(key=lambda student: student[1])

print(students)
```

**Output:**
```text
[('Amit', 80), ('Riya', 85), ('Priya', 95)]
```

## 8. Recursion

**Definition:** Recursion is a programming technique in which a function calls itself to solve a problem.

A recursive function needs:
- **Base case:** The condition that stops recursion.
- **Recursive case:** The part where the function calls itself.

**Example: Factorial using recursion**

```python
def factorial(n):
    if n == 0 or n == 1:
        return 1
    else:
        return n * factorial(n - 1)

print(factorial(5))
```

**Output:**
```text
120
```

**Explanation:**

```text
factorial(5)
= 5 * factorial(4)
= 5 * 4 * factorial(3)
= 5 * 4 * 3 * factorial(2)
= 5 * 4 * 3 * 2 * factorial(1)
= 120
```

**Important:** Without a proper base case, recursion may continue until Python raises a `RecursionError`.

## 9. Built-in Functions vs User-defined Functions

| Built-in Functions | User-defined Functions |
|---|---|
| Already provided by Python. | Created by programmers. |
| Can be used directly. | Must be defined before they are called during normal execution. |
| Examples: `print()`, `len()`, `sum()`, `max()`. | Examples: `greet()`, `calculate_area()`. |

**Example:**

```python
numbers = [10, 20, 30]

print(len(numbers))
print(sum(numbers))
print(max(numbers))
```

**Output:**
```text
3
60
30
```

## 10. Practical Python Programs Using Functions

### Program 1: Add Two Numbers

```python
def add(a, b):
    return a + b

num1 = 10
num2 = 20

print("Sum:", add(num1, num2))
```

**Output:**
```text
Sum: 30
```

### Program 2: Check Even or Odd

```python
def check_even_odd(num):
    if num % 2 == 0:
        return "Even"
    else:
        return "Odd"

print(check_even_odd(10))
print(check_even_odd(7))
```

**Output:**
```text
Even
Odd
```

### Program 3: Find the Largest of Three Numbers

```python
def largest(a, b, c):
    return max(a, b, c)

print("Largest:", largest(10, 25, 15))
```

**Output:**
```text
Largest: 25
```

### Program 4: Calculate Factorial

```python
def factorial(n):
    result = 1

    for i in range(1, n + 1):
        result *= i

    return result

print("Factorial:", factorial(5))
```

**Output:**
```text
Factorial: 120
```

### Program 5: Check Prime Number

```python
def is_prime(num):
    if num <= 1:
        return False

    for i in range(2, num):
        if num % i == 0:
            return False

    return True

print(is_prime(7))
print(is_prime(10))
```

**Output:**
```text
True
False
```

### Program 6: Calculate Area of a Circle

```python
def circle_area(radius):
    pi = 3.14159
    return pi * radius * radius

print("Area:", circle_area(5))
```

**Output:**
```text
Area: 78.53975
```

### Program 7: Convert Celsius to Fahrenheit

```python
def celsius_to_fahrenheit(celsius):
    return (celsius * 9/5) + 32

print(celsius_to_fahrenheit(25))
```

**Output:**
```text
77.0
```

### Program 8: Count Vowels in a String

```python
def count_vowels(text):
    count = 0

    for char in text.lower():
        if char in "aeiou":
            count += 1

    return count

print(count_vowels("Python Programming"))
```

**Output:**
```text
4
```

## 11. Practice Questions

Try solving these programs yourself using functions:

1. Write a function to find the square of a number.
2. Write a function to calculate the area of a rectangle.
3. Write a function to check whether a number is positive, negative, or zero.
4. Write a function to find the smallest of three numbers.
5. Write a function to reverse a string.
6. Write a function to check whether a string is a palindrome.
7. Write a function to calculate the sum of digits of a number.
8. Write a function to generate a multiplication table.
9. Write a function to count the number of words in a sentence.
10. Write a recursive function to calculate the sum of natural numbers.
11. Write a function using `*args` to calculate the average of multiple numbers.
12. Write a function using `**kwargs` to display student information.

## 12. Key Points to Remember

- `def` is used to define a function.
- A function executes when it is called.
- Parameters are variables in a function definition.
- Arguments are values passed during a function call.
- `return` sends a result back to the caller.
- `*args` accepts multiple positional arguments.
- `**kwargs` accepts multiple keyword arguments.
- Local variables are created inside functions.
- Global variables are created outside functions.
- Lambda functions are small anonymous functions.
- Recursion occurs when a function calls itself.
- Built-in functions are provided by Python, while user-defined functions are created by programmers.

---

**End of Python Functions Notes**
