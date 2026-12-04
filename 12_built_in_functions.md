# Python Comprehensions and Built-in Functions

Python notes covering list comprehensions, dictionary comprehensions, set comprehensions, conditional comprehensions, and commonly used built-in functions such as `map()`, `filter()`, `zip()`, `enumerate()`, `sorted()`, `any()`, and `all()`.

## 1. What are Comprehensions?

**Definition:** Comprehensions are a concise way of creating new collections such as lists, dictionaries, and sets using a single line of code.

They help us:
- Write shorter and cleaner code.
- Reduce unnecessary loops.
- Create collections efficiently.
- Apply conditions while creating collections.
- Transform existing data.

Python supports three main types of comprehensions:
1. List Comprehension.
2. Dictionary Comprehension.
3. Set Comprehension.

## 2. List Comprehension

**Definition:** List comprehension is a short way to create a new list using an existing iterable, such as a list, tuple, or range.

**Syntax:**

```python
new_list = [expression for item in iterable]
```

**Example:**

```python
numbers = [1, 2, 3, 4, 5]

squares = [x * x for x in numbers]

print(squares)
```

**Output:**

```text
[1, 4, 9, 16, 25]
```

Here:
- `x * x` is the expression.
- `x` represents each item.
- `numbers` is the iterable.
- The resulting values are stored in a new list.

### A. List Comprehension with Condition

A condition can be added to select specific elements.

**Syntax:**

```python
new_list = [expression for item in iterable if condition]
```

**Example:**

```python
numbers = [1, 2, 3, 4, 5, 6]

even_numbers = [x for x in numbers if x % 2 == 0]

print(even_numbers)
```

**Output:**

```text
[2, 4, 6]
```

### B. List Comprehension with if-else

We can use `if-else` to choose different values based on a condition.

**Syntax:**

```python
new_list = [value_if_true if condition else value_if_false for item in iterable]
```

**Example:**

```python
numbers = [1, 2, 3, 4, 5]

result = ["Even" if x % 2 == 0 else "Odd" for x in numbers]

print(result)
```

**Output:**

```text
['Odd', 'Even', 'Odd', 'Even', 'Odd']
```

### C. Nested List Comprehension

A nested list comprehension is used when working with nested iterables or multiple loops.

**Example:**

```python
matrix = [[1, 2], [3, 4], [5, 6]]

result = [x for row in matrix for x in row]

print(result)
```

**Output:**

```text
[1, 2, 3, 4, 5, 6]
```

## 3. Dictionary Comprehension

**Definition:** Dictionary comprehension is a short way to create a dictionary using an iterable and key-value pairs.

**Syntax:**

```python
new_dict = {key: value for item in iterable}
```

**Example:**

```python
numbers = [1, 2, 3, 4, 5]

squares = {x: x * x for x in numbers}

print(squares)
```

**Output:**

```text
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

### A. Dictionary Comprehension with Condition

**Example:**

```python
numbers = [1, 2, 3, 4, 5, 6]

even_squares = {x: x * x for x in numbers if x % 2 == 0}

print(even_squares)
```

**Output:**

```text
{2: 4, 4: 16, 6: 36}
```

### B. Creating a Dictionary Using Two Lists

**Example:**

```python
names = ["Priya", "Amit", "Riya"]
ages = [20, 21, 19]

students = {name: age for name, age in zip(names, ages)}

print(students)
```

**Output:**

```text
{'Priya': 20, 'Amit': 21, 'Riya': 19}
```

## 4. Set Comprehension

**Definition:** Set comprehension is a short way to create a set using an iterable. It automatically removes duplicate values.

**Syntax:**

```python
new_set = {expression for item in iterable}
```

**Example:**

```python
numbers = [1, 2, 2, 3, 4, 4, 5]

unique_numbers = {x for x in numbers}

print(unique_numbers)
```

**Output:**

```text
{1, 2, 3, 4, 5}
```

### Set Comprehension with Condition

**Example:**

```python
numbers = [1, 2, 3, 4, 5, 6]

even_numbers = {x for x in numbers if x % 2 == 0}

print(even_numbers)
```

**Output:**

```text
{2, 4, 6}
```

**Note:** Sets are unordered collections, so their displayed order is not guaranteed.

## 5. Generator Expressions

**Definition:** Generator expressions are similar to list comprehensions, but they generate values one at a time instead of storing all values in memory.

**Syntax:**

```python
generator = (expression for item in iterable)
```

**Example:**

```python
numbers = [1, 2, 3, 4, 5]

squares = (x * x for x in numbers)

for value in squares:
    print(value)
```

**Output:**

```text
1
4
9
16
25
```

**Difference between List Comprehension and Generator Expression:**

| List Comprehension | Generator Expression |
|---|---|
| Uses square brackets `[]`. | Uses parentheses `()`. |
| Creates a complete list. | Generates values one at a time. |
| Stores all results in memory. | Generally uses less memory. |
| Can be accessed multiple times. | Values are consumed as iterated. |

## 6. map() Function

**Definition:** The `map()` function applies a given function to every item in an iterable and returns a map iterator.

**Syntax:**

```python
map(function, iterable)
```

**Example:**

```python
numbers = [1, 2, 3, 4, 5]

squares = map(lambda x: x * x, numbers)

print(list(squares))
```

**Output:**

```text
[1, 4, 9, 16, 25]
```

Here:
- `map()` applies a function to every element.
- `lambda` creates a small anonymous function.
- `list()` converts the map iterator into a list.

### Example: Convert Strings into Integers

```python
numbers = ["10", "20", "30", "40"]

result = list(map(int, numbers))

print(result)
```

**Output:**

```text
[10, 20, 30, 40]
```

## 7. filter() Function

**Definition:** The `filter()` function selects elements from an iterable based on a condition. It returns a filter iterator containing elements for which the function returns `True`.

**Syntax:**

```python
filter(function, iterable)
```

**Example:**

```python
numbers = [1, 2, 3, 4, 5, 6]

even_numbers = filter(lambda x: x % 2 == 0, numbers)

print(list(even_numbers))
```

**Output:**

```text
[2, 4, 6]
```

### Example: Filter Students Who Passed

```python
marks = [35, 80, 25, 90, 45, 30]

passed = list(filter(lambda x: x >= 35, marks))

print(passed)
```

**Output:**

```text
[35, 80, 90, 45]
```

## 8. zip() Function

**Definition:** The `zip()` function combines elements from two or more iterables into pairs or tuples based on their positions.

**Syntax:**

```python
zip(iterable1, iterable2)
```

**Example:**

```python
names = ["Priya", "Amit", "Riya"]
ages = [20, 21, 19]

result = zip(names, ages)

print(list(result))
```

**Output:**

```text
[('Priya', 20), ('Amit', 21), ('Riya', 19)]
```

### Example: Using zip() in a Loop

```python
names = ["Priya", "Amit", "Riya"]
marks = [90, 85, 95]

for name, mark in zip(names, marks):
    print(name, mark)
```

**Output:**

```text
Priya 90
Amit 85
Riya 95
```

**Important:** By default, `zip()` stops when the shortest iterable is exhausted.

## 9. enumerate() Function

**Definition:** The `enumerate()` function adds a counter to an iterable and returns pairs containing an index and its corresponding value.

**Syntax:**

```python
enumerate(iterable, start=0)
```

**Example:**

```python
fruits = ["Apple", "Banana", "Mango"]

for index, fruit in enumerate(fruits):
    print(index, fruit)
```

**Output:**

```text
0 Apple
1 Banana
2 Mango
```

### Starting the Index from 1

```python
fruits = ["Apple", "Banana", "Mango"]

for index, fruit in enumerate(fruits, start=1):
    print(index, fruit)
```

**Output:**

```text
1 Apple
2 Banana
3 Mango
```

## 10. sorted() Function

**Definition:** The `sorted()` function returns a new sorted list from the elements of an iterable without modifying the original iterable.

**Syntax:**

```python
sorted(iterable, key=None, reverse=False)
```

**Example:**

```python
numbers = [5, 2, 8, 1, 3]

result = sorted(numbers)

print(result)
```

**Output:**

```text
[1, 2, 3, 5, 8]
```

### A. Sorting in Descending Order

```python
numbers = [5, 2, 8, 1, 3]

result = sorted(numbers, reverse=True)

print(result)
```

**Output:**

```text
[8, 5, 3, 2, 1]
```

### B. Sorting Strings

```python
names = ["Riya", "Amit", "Priya", "Neha"]

result = sorted(names)

print(result)
```

**Output:**

```text
['Amit', 'Neha', 'Priya', 'Riya']
```

### C. Sorting Using key

The `key` parameter specifies a function used to determine the sorting order.

```python
words = ["apple", "banana", "kiwi", "mango"]

result = sorted(words, key=len)

print(result)
```

**Output:**

```text
['kiwi', 'apple', 'mango', 'banana']
```

## 11. any() Function

**Definition:** The `any()` function returns `True` if at least one element in an iterable is true. Otherwise, it returns `False`.

**Syntax:**

```python
any(iterable)
```

**Example:**

```python
numbers = [1, 3, 5, 8]

result = any(x % 2 == 0 for x in numbers)

print(result)
```

**Output:**

```text
True
```

Here, at least one number is even.

### Another Example

```python
values = [False, False, True]

print(any(values))
```

**Output:**

```text
True
```

## 12. all() Function

**Definition:** The `all()` function returns `True` if every element in an iterable is true. Otherwise, it returns `False`.

**Syntax:**

```python
all(iterable)
```

**Example:**

```python
numbers = [2, 4, 6, 8]

result = all(x % 2 == 0 for x in numbers)

print(result)
```

**Output:**

```text
True
```

Here, all numbers are even.

### Another Example

```python
values = [True, True, False]

print(all(values))
```

**Output:**

```text
False
```

## 13. Difference Between any() and all()

| any() | all() |
|---|---|
| Returns `True` if at least one element is true. | Returns `True` if every element is true. |
| Returns `False` if all elements are false. | Returns `False` if at least one element is false. |
| Checks whether any condition is satisfied. | Checks whether all conditions are satisfied. |

**Important:** Both `any()` and `all()` return `True` for an empty iterable.

## 14. Difference Between map(), filter(), and List Comprehension

| Feature | map() | filter() | List Comprehension |
|---|---|---|---|
| Purpose | Transforms elements. | Selects elements. | Creates a new list. |
| Function | Applies a function. | Applies a condition. | Uses an expression and optional condition. |
| Result | Map iterator. | Filter iterator. | List. |
| Example | Square numbers. | Select even numbers. | Square or select numbers. |

### Example Using All Three

```python
numbers = [1, 2, 3, 4, 5, 6]

# map()
squares = list(map(lambda x: x * x, numbers))

# filter()
even = list(filter(lambda x: x % 2 == 0, numbers))

# List comprehension
odd = [x for x in numbers if x % 2 != 0]

print("Squares:", squares)
print("Even:", even)
print("Odd:", odd)
```

**Output:**

```text
Squares: [1, 4, 9, 16, 25, 36]
Even: [2, 4, 6]
Odd: [1, 3, 5]
```

## 15. Practical Python Programs Using Comprehensions and Built-in Functions

### Program 1: Create a List of Squares

```python
numbers = [1, 2, 3, 4, 5]

squares = [x ** 2 for x in numbers]

print(squares)
```

**Output:**

```text
[1, 4, 9, 16, 25]
```

### Program 2: Find Even Numbers Using List Comprehension

```python
numbers = [10, 15, 20, 25, 30, 35]

even = [x for x in numbers if x % 2 == 0]

print(even)
```

**Output:**

```text
[10, 20, 30]
```

### Program 3: Create a Dictionary of Number Squares

```python
numbers = [1, 2, 3, 4, 5]

squares = {x: x ** 2 for x in numbers}

print(squares)
```

**Output:**

```text
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

### Program 4: Remove Duplicates Using Set Comprehension

```python
numbers = [1, 2, 2, 3, 4, 4, 5]

unique = {x for x in numbers}

print(unique)
```

**Output:**

```text
{1, 2, 3, 4, 5}
```

### Program 5: Multiply Numbers Using map()

```python
numbers = [1, 2, 3, 4, 5]

result = list(map(lambda x: x * 10, numbers))

print(result)
```

**Output:**

```text
[10, 20, 30, 40, 50]
```

### Program 6: Find Positive Numbers Using filter()

```python
numbers = [-5, 10, -2, 20, 0, 15]

positive = list(filter(lambda x: x > 0, numbers))

print(positive)
```

**Output:**

```text
[10, 20, 15]
```

### Program 7: Combine Two Lists Using zip()

```python
names = ["Priya", "Amit", "Riya"]
marks = [90, 85, 95]

for name, mark in zip(names, marks):
    print(name, ":", mark)
```

**Output:**

```text
Priya : 90
Amit : 85
Riya : 95
```

### Program 8: Display List Elements with Index Using enumerate()

```python
subjects = ["Python", "Java", "SQL", "Linux"]

for index, subject in enumerate(subjects, start=1):
    print(index, subject)
```

**Output:**

```text
1 Python
2 Java
3 SQL
4 Linux
```

### Program 9: Sort Numbers in Ascending and Descending Order

```python
numbers = [50, 10, 40, 20, 30]

ascending = sorted(numbers)
descending = sorted(numbers, reverse=True)

print("Ascending:", ascending)
print("Descending:", descending)
```

**Output:**

```text
Ascending: [10, 20, 30, 40, 50]
Descending: [50, 40, 30, 20, 10]
```

### Program 10: Check Whether Any Number is Even

```python
numbers = [1, 3, 5, 8, 9]

result = any(x % 2 == 0 for x in numbers)

print(result)
```

**Output:**

```text
True
```

### Program 11: Check Whether All Numbers are Positive

```python
numbers = [10, 20, 30, 40]

result = all(x > 0 for x in numbers)

print(result)
```

**Output:**

```text
True
```

### Program 12: Convert Names into Uppercase Using map()

```python
names = ["priya", "amit", "riya"]

result = list(map(str.upper, names))

print(result)
```

**Output:**

```text
['PRIYA', 'AMIT', 'RIYA']
```

## 16. Practice Questions

Try solving these programs yourself:

1. Create a list of squares of numbers from 1 to 10 using list comprehension.
2. Create a list containing only even numbers from an existing list.
3. Create a list containing only odd numbers using list comprehension.
4. Use if-else inside list comprehension to identify even and odd numbers.
5. Create a dictionary containing numbers and their squares.
6. Create a dictionary containing only even numbers and their squares.
7. Remove duplicate elements from a list using set comprehension.
8. Create a generator expression for the cubes of numbers.
9. Use `map()` to multiply every number in a list by 5.
10. Use `map()` to convert a list of strings into integers.
11. Use `filter()` to extract even numbers from a list.
12. Use `filter()` to extract positive numbers from a list.
13. Use `zip()` to combine two lists of student names and marks.
14. Use `enumerate()` to display list elements with their index.
15. Sort a list of numbers in ascending order using `sorted()`.
16. Sort a list of numbers in descending order.
17. Use `sorted()` to arrange names alphabetically.
18. Use `any()` to check whether a list contains an even number.
19. Use `all()` to check whether every number in a list is positive.
20. Create a program that uses `map()`, `filter()`, and list comprehension together.

## 17. Key Points to Remember

- Comprehensions provide a shorter way to create collections.
- List comprehension creates a list using square brackets `[]`.
- Dictionary comprehension creates key-value pairs using `{}`.
- Set comprehension creates unique elements using `{}`.
- Generator expressions generate values one at a time using `()`.
- Conditions can be used inside comprehensions.
- `map()` applies a function to every element.
- `filter()` selects elements based on a condition.
- `zip()` combines elements from multiple iterables.
- `enumerate()` provides an index and value.
- `sorted()` returns a new sorted list.
- `any()` returns `True` if at least one element is true.
- `all()` returns `True` if every element is true.
- `lambda` is used to create small anonymous functions.
- `list()` converts an iterable into a list.
- Comprehensions and built-in functions help write clean and readable Python code.

---

**End of Python Comprehensions and Built-in Functions Notes**
