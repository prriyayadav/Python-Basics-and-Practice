# Python Modules and Package

python notes covering modules, importing modules, built-in modules, user-defined modules, aliases, the `dir()` function, packages, the `__name__` variable, and practical programs.

## 1. What is a Module?

**Definition:** A module is a Python file (`.py`) containing functions, variables, and classes that can be reused in other Python programs.

Modules help us:
- Reuse code.
- Organise programs.
- Avoid writing the same code repeatedly.
- Make large projects easier to maintain.

**Example:**

```python
import math

print(math.sqrt(25))
```

**Output:**
```text
5.0
```

Here, `math` is a built-in Python module, and `sqrt()` is one of its functions.

## 2. Importing Modules

**Definition:** The `import` statement is used to access the functions, variables, and classes available in a module.

### A. Import an Entire Module

```python
import math

print(math.pi)
print(math.factorial(5))
```

**Output:**
```text
3.141592653589793
120
```

### B. Import a Specific Function

The `from` keyword allows us to import a particular function or variable.

```python
from math import sqrt

print(sqrt(36))
```

**Output:**
```text
6.0
```

### C. Import Multiple Functions

```python
from math import sqrt, factorial

print(sqrt(49))
print(factorial(4))
```

**Output:**
```text
7.0
24
```

## 3. Using Aliases

**Definition:** An alias is an alternative name given to a module or imported function using the `as` keyword.

### A. Module Alias

```python
import math as m

print(m.sqrt(64))
print(m.pi)
```

**Output:**
```text
8.0
3.141592653589793
```

### B. Function Alias

```python
from math import factorial as fact

print(fact(5))
```

**Output:**
```text
120
```

## 4. Built-in Python Modules

**Definition:** Built-in or standard-library modules are modules provided with Python that offer ready-to-use functionality.

Some commonly used modules are:

| Module | Purpose |
|---|---|
| `math` | Mathematical operations. |
| `random` | Generates random values. |
| `datetime` | Works with dates and times. |
| `os` | Interacts with the operating system. |
| `sys` | Provides access to Python interpreter information and functions. |
| `statistics` | Performs statistical calculations. |
| `calendar` | Works with calendars. |
| `json` | Encodes and decodes JSON data. |

### A. Math Module

```python
import math

print(math.sqrt(81))
print(math.factorial(5))
print(math.ceil(4.2))
print(math.floor(4.8))
```

**Output:**
```text
9.0
120
5
4
```

### B. Random Module

```python
import random

print(random.randint(1, 10))
```

**Output:** A random integer between 1 and 10, inclusive.

Another example:

```python
import random

fruits = ["Apple", "Mango", "Banana"]

print(random.choice(fruits))
```

**Output:** One randomly selected fruit from the list.

### C. Datetime Module

```python
import datetime

today = datetime.date.today()

print("Today's date:", today)
```

**Output:** Displays the current date in `YYYY-MM-DD` format.

### D. Statistics Module

```python
import statistics

numbers = [10, 20, 30, 40, 50]

print(statistics.mean(numbers))
print(statistics.median(numbers))
```

**Output:**
```text
30
30
```

### E. Calendar Module

```python
import calendar

print(calendar.month(2026, 12))
```

**Output:** Displays the calendar for December 2026.

## 5. Creating a User-defined Module

**Definition:** A user-defined module is a Python file created by a programmer to store reusable functions, variables, or classes.

Let's create two Python files in the same folder.

**File 1: calculator.py**

```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b
```

**File 2: main.py**

```python
import calculator

print(calculator.add(10, 20))
print(calculator.subtract(20, 5))
print(calculator.multiply(4, 5))
```

**Output:**
```text
30
15
20
```

**Explanation:**
- `calculator.py` contains reusable functions.
- `main.py` imports the calculator module.
- The functions are called using `calculator.function_name()`.

Both files should be saved in the same folder for this example.

## 6. The dir() Function

**Definition:** The `dir()` function returns a list of names defined by a module or available in an object.

**Example:**

```python
import math

print(dir(math))
```

**Output:** A list of available names in the math module, including functions and constants such as `sqrt`, `factorial`, and `pi`.

## 7. What is a Package?

**Definition:** A package is a way of organising related Python modules into directories.

Packages help organise large projects into smaller, manageable sections.

**Example folder structure:**

```text
my_project/
│
├── main.py
│
└── mypackage/
    ├── __init__.py
    ├── calculator.py
    └── greetings.py
```

Here:
- `mypackage` is the package.
- `calculator.py` and `greetings.py` are modules.
- `__init__.py` is commonly used to mark a regular package and can contain package initialisation code.

### Importing from a Package

**File: mypackage/calculator.py**

```python
def add(a, b):
    return a + b
```

**File: mypackage/greetings.py**

```python
def greet():
    print("Welcome to Python Packages!")
```

**File: main.py**

```python
from mypackage.calculator import add
from mypackage.greetings import greet

print(add(10, 20))
greet()
```

**Output:**
```text
30
Welcome to Python Packages!
```

## 8. Difference Between Module and Package

| Module | Package |
|---|---|
| A single Python file. | A directory that organises related modules and possibly subpackages. |
| Usually has a `.py` extension. | Usually contains multiple Python modules. |
| Used to organise related code. | Used to organise larger collections of code. |
| Example: `calculator.py` | Example: `mypackage/` |

## 9. The __name__ Variable

**Definition:** `__name__` is a special built-in variable that identifies how a Python module is being used.

- When a Python file is run directly, its `__name__` value is `"__main__"`.
- When it is imported as a module, its `__name__` is usually the module's name.

**Example:**

```python
def greet():
    print("Hello!")

if __name__ == "__main__":
    greet()
```

**Output when the file is run directly:**
```text
Hello!
```

**Why is it used?**

It allows us to write code that runs only when a file is executed directly, rather than when it is imported into another file.

## 10. The import * Statement

**Definition:** The `from module import *` statement imports names from a module into the current namespace.

**Example:**

```python
from math import *

print(sqrt(25))
print(factorial(5))
```

**Output:**
```text
5.0
120
```

**Important:** Using `import *` is generally discouraged in larger projects because it can make it difficult to identify where names come from and may cause naming conflicts. Prefer importing the module or specific names.

## 11. Installing External Packages Using pip

**Definition:** `pip` is Python's package installer. It is used to install and manage third-party packages.

For example, to install the `requests` package:

```bash
python -m pip install requests
```

To use it:

```python
import requests

response = requests.get("https://example.com")

print(response.status_code)
```

**Output:** Usually `200` if the example website responds successfully. The actual result depends on the network request.

Other useful pip commands:

```bash
python -m pip --version
python -m pip list
python -m pip show requests
python -m pip uninstall requests
```

## 12. Practical Python Programs Using Modules

### Program 1: Generate a Random Number

```python
import random

number = random.randint(1, 100)

print("Random number:", number)
```

### Program 2: Calculate Square Root

```python
import math

num = 144

print("Square root:", math.sqrt(num))
```

**Output:**
```text
Square root: 12.0
```

### Program 3: Find the Average of Numbers

```python
import statistics

numbers = [10, 20, 30, 40, 50]

average = statistics.mean(numbers)

print("Average:", average)
```

**Output:**
```text
Average: 30
```

### Program 4: Display Current Date and Time

```python
import datetime

current = datetime.datetime.now()

print("Current date and time:", current)
```

**Output:** Displays the current date and time.

### Program 5: Create a Simple Calculator Module

**File: operations.py**

```python
def add(a, b):
    return a + b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        return "Cannot divide by zero"

    return a / b
```

**File: main.py**

```python
import operations

print(operations.add(10, 5))
print(operations.multiply(10, 5))
print(operations.divide(10, 5))
```

**Output:**
```text
15
50
2.0
```

## 13. Practice Questions

Try solving these questions yourself:

1. Import the `math` module and calculate the square root of 256.
2. Use the `random` module to generate a random number between 1 and 50.
3. Use the `statistics` module to calculate the mean and median of a list.
4. Display the current date using the `datetime` module.
5. Create a user-defined module containing functions for addition, subtraction, multiplication, and division.
6. Import only the `sqrt()` function from the math module.
7. Create a module containing a function to check whether a number is even or odd.
8. Create a package containing two modules: one for mathematical operations and another for greetings.
9. Use the `dir()` function to display the available names in the random module.
10. Write a program using `if __name__ == "__main__":`.

## 14. Key Points to Remember

- A module is a Python file containing reusable code.
- `import` is used to access a module.
- `from` imports specific names from a module.
- `as` creates an alias.
- Python provides many standard-library modules.
- User-defined modules are created by programmers.
- A package organises related modules into directories.
- `dir()` displays available names in a module or object.
- `__name__` identifies how a module is being used.
- `pip` installs and manages third-party packages.
- `if __name__ == "__main__":` is used to control code execution when a file is run directly.

---

**End of Python Modules and Packages Notes**
