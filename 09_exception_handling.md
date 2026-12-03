# Python Exception Handling

python notes covering errors, exceptions, try, except, else, finally, multiple exceptions, raising exceptions, custom exceptions, and practical programs.

## 1. What is Exception Handling?

**Definition:** Exception handling is a mechanism in Python used to handle runtime errors so that a program can continue or terminate gracefully instead of crashing unexpectedly.

An exception is an error or unexpected event that occurs while a program is running.

**Example without exception handling:**

```python
num1 = 10
num2 = 0

result = num1 / num2

print(result)
```

**Output:**
```text
ZeroDivisionError: division by zero
```

The program stops because division by zero is not allowed.

## 2. Types of Errors in Python

Python errors can be broadly understood as:

### A. Syntax Errors

**Definition:** Syntax errors occur when Python code does not follow the correct language rules.

**Example:**

```python
if 10 > 5
    print("10 is greater")
```

**Output:**
```text
SyntaxError: expected ':'
```

The colon is missing after the `if` condition.

### B. Runtime Errors

**Definition:** Runtime errors occur while a program is executing.

**Example:**

```python
num = 10 / 0
```

**Output:**
```text
ZeroDivisionError: division by zero
```

### C. Logical Errors

**Definition:** Logical errors occur when a program runs successfully but produces an incorrect result because the logic is wrong.

**Example:**

```python
length = 10
width = 5

area = length + width

print("Area:", area)
```

**Output:**
```text
Area: 15
```

The program runs, but the correct area should be calculated using multiplication.

## 3. Common Python Exceptions

| Exception | Meaning |
|---|---|
| `ZeroDivisionError` | Division or modulo by zero. |
| `ValueError` | A value has an inappropriate format or value. |
| `TypeError` | An operation is applied to an incompatible type. |
| `NameError` | A variable or name is not defined. |
| `IndexError` | A sequence index is out of range. |
| `KeyError` | A dictionary key does not exist. |
| `FileNotFoundError` | A requested file cannot be found. |
| `AttributeError` | An object does not have the requested attribute. |
| `ImportError` | An import cannot be completed. |
| `ModuleNotFoundError` | A requested module cannot be found. |

## 4. The try and except Blocks

**Definition:** The `try` block contains code that might raise an exception. The `except` block handles an exception if it occurs.

**Syntax:**

```python
try:
    # Code that may cause an exception
except:
    # Code to handle the exception
```

**Example:**

```python
try:
    num1 = 10
    num2 = 0

    result = num1 / num2

    print(result)

except:
    print("An error occurred")
```

**Output:**
```text
An error occurred
```

**Explanation:**
- Python executes the code inside `try`.
- If an exception occurs, Python moves to `except`.
- The error-handling code is executed instead of allowing the exception to remain unhandled.

**Best practice:** Catch specific exceptions instead of using a bare `except` whenever possible.

## 5. Handling Specific Exceptions

We can use different `except` blocks to handle different types of errors.

**Example:**

```python
try:
    num = int(input("Enter a number: "))
    result = 100 / num

    print("Result:", result)

except ValueError:
    print("Please enter a valid integer.")

except ZeroDivisionError:
    print("Cannot divide by zero.")
```

**Possible outputs:**

If the user enters `abc`:

```text
Please enter a valid integer.
```

If the user enters `0`:

```text
Cannot divide by zero.
```

If the user enters `10`:

```text
Result: 10.0
```

## 6. The else Block

**Definition:** The `else` block executes only when no exception occurs in the corresponding `try` block.

**Example:**

```python
try:
    num = 10 / 2

except ZeroDivisionError:
    print("Cannot divide by zero.")

else:
    print("Result:", num)
```

**Output:**
```text
Result: 5.0
```

**Important:** The `else` block does not execute if an exception occurs in the `try` block.

## 7. The finally Block

**Definition:** The `finally` block executes whether an exception occurs or not. It is commonly used for cleanup operations.

**Example:**

```python
try:
    num = 10 / 2
    print(num)

except ZeroDivisionError:
    print("Division error.")

finally:
    print("Program execution completed.")
```

**Output:**
```text
5.0
Program execution completed.
```

**Important:** `finally` is commonly used to close files or release resources. It normally executes even when an exception occurs.

## 8. Using try, except, else, and finally Together

All four blocks can be used together.

**Example:**

```python
try:
    num = int(input("Enter a number: "))
    result = 100 / num

except ValueError:
    print("Invalid input.")

except ZeroDivisionError:
    print("Cannot divide by zero.")

else:
    print("Result:", result)

finally:
    print("Execution completed.")
```

**Possible output when input is 10:**

```text
Result: 10.0
Execution completed.
```

## 9. Handling Multiple Exceptions in One Block

Python allows us to handle multiple exception types in a single `except` block using a tuple.

**Example:**

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num

except (ValueError, ZeroDivisionError):
    print("Please enter a valid non-zero number.")
```

**Output for input 0 or abc:**

```text
Please enter a valid non-zero number.
```

## 10. The raise Keyword

**Definition:** The `raise` keyword is used to manually generate an exception when a particular condition is not satisfied.

**Example:**

```python
age = 15

if age < 18:
    raise ValueError("Age must be 18 or above.")

print("Eligible")
```

**Output:**
```text
ValueError: Age must be 18 or above.
```

**Another example:**

```python
num = -5

if num < 0:
    raise ValueError("Negative numbers are not allowed.")

print(num)
```

**Output:**
```text
ValueError: Negative numbers are not allowed.
```

## 11. Creating Custom Exceptions

**Definition:** A custom exception is an exception created by a programmer to handle specific situations in an application.

Custom exceptions are usually created by defining a class that inherits from Python's built-in `Exception` class.

**Example:**

```python
class AgeError(Exception):
    pass

age = 15

try:
    if age < 18:
        raise AgeError("You must be 18 or above.")

except AgeError as e:
    print(e)
```

**Output:**
```text
You must be 18 or above.
```

**Explanation:**
- `AgeError` is our custom exception class.
- It inherits from `Exception`.
- `raise` generates the custom exception.
- `except` catches and handles it.
- `e` stores the exception object.

## 12. The as Keyword in Exception Handling

**Definition:** The `as` keyword allows us to store the exception object in a variable so that we can access its error message.

**Example:**

```python
try:
    num = 10 / 0

except ZeroDivisionError as e:
    print("Error:", e)
```

**Output:**
```text
Error: division by zero
```

## 13. Difference Between Error and Exception

| Error | Exception |
|---|---|
| A general term for a problem in a program. | An event that interrupts normal program execution. |
| Can include syntax and logical mistakes. | Can often be handled using `try` and `except`. |
| Not every error is handled through exception handling. | Unhandled exceptions cause program execution to stop. |

## 14. Practical Python Programs Using Exception Handling

### Program 1: Safe Division

```python
try:
    a = int(input("Enter first number: "))
    b = int(input("Enter second number: "))

    result = a / b

except ValueError:
    print("Enter valid integers.")

except ZeroDivisionError:
    print("Cannot divide by zero.")

else:
    print("Result:", result)
```

### Program 2: Handle Invalid Input

```python
try:
    age = int(input("Enter your age: "))

    print("Your age is:", age)

except ValueError:
    print("Please enter a valid age.")
```

### Program 3: Handle List Index Error

```python
numbers = [10, 20, 30]

try:
    print(numbers[5])

except IndexError:
    print("Index does not exist.")
```

**Output:**
```text
Index does not exist.
```

### Program 4: Handle Dictionary Key Error

```python
student = {
    "name": "Priya",
    "age": 20
}

try:
    print(student["marks"])

except KeyError:
    print("The requested key does not exist.")
```

**Output:**
```text
The requested key does not exist.
```

### Program 5: Handle File Not Found Error

```python
try:
    file = open("data.txt", "r")
    print(file.read())
    file.close()

except FileNotFoundError:
    print("File not found.")
```

**Output if the file does not exist:**
```text
File not found.
```

### Program 6: Validate Age Using raise

```python
try:
    age = int(input("Enter your age: "))

    if age < 0:
        raise ValueError("Age cannot be negative.")

    print("Age:", age)

except ValueError as e:
    print("Error:", e)
```

## 15. Best Practices for Exception Handling

- Handle specific exceptions whenever possible.
- Avoid using bare `except` unnecessarily.
- Do not use exception handling to hide programming mistakes.
- Keep error messages clear and meaningful.
- Use `finally` for cleanup operations.
- Use custom exceptions when an application needs specific error types.
- Avoid placing too much unrelated code inside a single `try` block.

## 16. Practice Questions

Try solving these programs yourself:

1. Write a program to handle division by zero.
2. Write a program that handles invalid integer input.
3. Handle an `IndexError` when accessing a list element.
4. Handle a `KeyError` when accessing a dictionary.
5. Write a program using `try`, `except`, and `finally`.
6. Write a program using `try`, `except`, and `else`.
7. Create a program that raises a `ValueError` if a number is negative.
8. Create a custom exception for invalid marks (marks should be between 0 and 100).
9. Write a program that handles both `ValueError` and `ZeroDivisionError`.
10. Write a program that handles a missing file using `FileNotFoundError`.

## 17. Key Points to Remember

- Exception handling manages runtime exceptions.
- `try` contains code that may raise an exception.
- `except` handles exceptions.
- `else` executes when no exception occurs in the `try` block.
- `finally` executes whether an exception occurs or not.
- `raise` manually generates an exception.
- `as` stores the exception object in a variable.
- Custom exceptions are created by inheriting from `Exception`.
- Specific exceptions should be handled whenever possible.

---

**End of Python Exception Handling Notes**
