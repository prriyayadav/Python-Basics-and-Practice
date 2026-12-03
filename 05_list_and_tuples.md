# Python Lists and Tuples

Python notes covering lists, tuples, indexing, slicing, list methods, tuple methods, nested lists, iteration, packing, unpacking, and practical programming examples.

# Part 1: Python Lists

## 1. What is a List?

**Definition:** A list is an ordered and mutable collection of elements in Python. It can store multiple values of different data types in a single variable.

**Features of Lists:**
- Ordered: Elements maintain their insertion order.
- Mutable: Elements can be modified after creation.
- Allows duplicates: The same value can appear multiple times.
- Supports different data types: Can store integers, strings, floats, and other objects.

**Syntax:**

```python
list_name = [element1, element2, element3]
```

**Example:**

```python
fruits = ["Apple", "Banana", "Mango"]

print(fruits)
```

**Output:**

```text
['Apple', 'Banana', 'Mango']
```

## 2. Creating a List

**Definition:** Lists are created by placing elements inside square brackets `[]`, separated by commas.

**Example:**

```python
numbers = [10, 20, 30, 40]
names = ["Priya", "Rahul", "Aman"]
mixed = [10, "Python", 5.5, True]
empty = []

print(numbers)
print(names)
print(mixed)
print(empty)
```

**Output:**

```text
[10, 20, 30, 40]
['Priya', 'Rahul', 'Aman']
[10, 'Python', 5.5, True]
[]
```

## 3. Accessing List Elements (Indexing)

**Definition:** Indexing is used to access individual elements from a list using their position.

Python supports two types of indexing:

- Positive indexing: Starts from 0.
- Negative indexing: Starts from -1.

**Example:**

```python
fruits = ["Apple", "Banana", "Mango", "Orange"]

print(fruits[0])
print(fruits[2])
print(fruits[-1])
print(fruits[-2])
```

**Output:**

```text
Apple
Mango
Orange
Mango
```

**Explanation:**

| Element | Positive Index | Negative Index |
|---|---:|---:|
| Apple | 0 | -4 |
| Banana | 1 | -3 |
| Mango | 2 | -2 |
| Orange | 3 | -1 |

## 4. List Slicing

**Definition:** List slicing is used to extract a portion of a list using start, stop, and step values.

**Syntax:**

```python
list_name[start:stop:step]
```

- Start: Starting index (included).
- Stop: Ending index (excluded).
- Step: Number of positions to move.

**Example:**

```python
numbers = [10, 20, 30, 40, 50, 60]

print(numbers[1:4])
print(numbers[:3])
print(numbers[2:])
print(numbers[::2])
print(numbers[::-1])
```

**Output:**

```text
[20, 30, 40]
[10, 20, 30]
[30, 40, 50, 60]
[10, 30, 50]
[60, 50, 40, 30, 20, 10]
```

## 5. Modifying List Elements

**Definition:** Lists are mutable, meaning their elements can be changed after the list is created.

**Example:**

```python
fruits = ["Apple", "Banana", "Mango"]

fruits[1] = "Orange"

print(fruits)
```

**Output:**

```text
['Apple', 'Orange', 'Mango']
```

## 6. Adding Elements to a List

Python provides different methods to add elements to a list.

### a. append()

**Definition:** The `append()` method adds one element to the end of a list.

**Example:**

```python
numbers = [10, 20, 30]

numbers.append(40)

print(numbers)
```

**Output:**

```text
[10, 20, 30, 40]
```

### b. insert()

**Definition:** The `insert()` method adds an element at a specified index.

**Syntax:**

```python
list_name.insert(index, element)
```

**Example:**

```python
numbers = [10, 20, 40]

numbers.insert(2, 30)

print(numbers)
```

**Output:**

```text
[10, 20, 30, 40]
```

### c. extend()

**Definition:** The `extend()` method adds all elements from another iterable to the end of a list.

**Example:**

```python
numbers = [10, 20, 30]

numbers.extend([40, 50])

print(numbers)
```

**Output:**

```text
[10, 20, 30, 40, 50]
```

## 7. Removing Elements from a List

### a. remove()

**Definition:** The `remove()` method removes the first occurrence of a specified value.

**Example:**

```python
numbers = [10, 20, 30, 20]

numbers.remove(20)

print(numbers)
```

**Output:**

```text
[10, 30, 20]
```

### b. pop()

**Definition:** The `pop()` method removes and returns an element from a specified index. If no index is provided, it removes the last element.

**Example:**

```python
numbers = [10, 20, 30, 40]

numbers.pop()

print(numbers)

numbers.pop(1)

print(numbers)
```

**Output:**

```text
[10, 20, 30]
[10, 30]
```

### c. del

**Definition:** The `del` statement deletes an element or a portion of a list using its index or slice.

**Example:**

```python
numbers = [10, 20, 30, 40]

del numbers[1]

print(numbers)
```

**Output:**

```text
[10, 30, 40]
```

### d. clear()

**Definition:** The `clear()` method removes all elements from a list.

**Example:**

```python
numbers = [10, 20, 30]

numbers.clear()

print(numbers)
```

**Output:**

```text
[]
```

## 8. Common List Methods

**Definition:** List methods are built-in operations used to add, remove, sort, and manipulate list elements.

| Method | Meaning |
|---|---|
| `append()` | Adds an element at the end |
| `insert()` | Adds an element at a specified position |
| `extend()` | Adds multiple elements |
| `remove()` | Removes the first matching element |
| `pop()` | Removes and returns an element |
| `clear()` | Removes all elements |
| `index()` | Returns the index of an element |
| `count()` | Counts occurrences of an element |
| `sort()` | Sorts the original list |
| `reverse()` | Reverses the original list |
| `copy()` | Creates a shallow copy of the list |

**Example:**

```python
numbers = [40, 10, 30, 20, 10]

print(numbers.count(10))
print(numbers.index(30))

numbers.sort()
print(numbers)

numbers.reverse()
print(numbers)
```

**Output:**

```text
2
2
[10, 10, 20, 30, 40]
[40, 30, 20, 10, 10]
```

## 9. Sorting a List

**Definition:** Sorting means arranging list elements in ascending or descending order.

**Example 1: Ascending order**

```python
numbers = [50, 20, 40, 10, 30]

numbers.sort()

print(numbers)
```

**Output:**

```text
[10, 20, 30, 40, 50]
```

**Example 2: Descending order**

```python
numbers = [50, 20, 40, 10, 30]

numbers.sort(reverse=True)

print(numbers)
```

**Output:**

```text
[50, 40, 30, 20, 10]
```

**Note:** The `sort()` method modifies the original list. The built-in `sorted()` function returns a new sorted list without changing the original.

## 10. Iterating Through a List

**Definition:** Iteration means accessing each element of a list one by one using a loop.

**Example:**

```python
fruits = ["Apple", "Banana", "Mango"]

for fruit in fruits:
    print(fruit)
```

**Output:**

```text
Apple
Banana
Mango
```

## 11. Nested Lists

**Definition:** A nested list is a list that contains one or more lists as its elements.

**Example:**

```python
numbers = [
    [10, 20],
    [30, 40],
    [50, 60]
]

print(numbers)
print(numbers[0])
print(numbers[1][1])
```

**Output:**

```text
[[10, 20], [30, 40], [50, 60]]
[10, 20]
40
```

## 12. Basic Program: Find the Largest Element in a List

**Definition:** This program finds the largest number in a list using the `max()` function.

**Code:**

```python
numbers = [10, 50, 30, 80, 20]

largest = max(numbers)

print("Largest element:", largest)
```

**Output:**

```text
Largest element: 80
```

## 13. Basic Program: Find the Smallest Element in a List

**Definition:** This program finds the smallest number in a list using the `min()` function.

**Code:**

```python
numbers = [10, 50, 30, 80, 20]

smallest = min(numbers)

print("Smallest element:", smallest)
```

**Output:**

```text
Smallest element: 10
```

## 14. Basic Program: Calculate the Sum of List Elements

**Definition:** This program calculates the total of all numbers in a list using the `sum()` function.

**Code:**

```python
numbers = [10, 20, 30, 40]

total = sum(numbers)

print("Sum:", total)
```

**Output:**

```text
Sum: 100
```

## 15. Basic Program: Remove Duplicate Elements

**Definition:** This program removes duplicate elements from a list while preserving their original order.

**Code:**

```python
numbers = [10, 20, 10, 30, 20, 40]

unique = []

for number in numbers:
    if number not in unique:
        unique.append(number)

print(unique)
```

**Output:**

```text
[10, 20, 30, 40]
```

## 16. Basic Program: Find the Second Largest Number

**Definition:** This program finds the second-largest distinct number in a list.

**Code:**

```python
numbers = [10, 50, 30, 80, 20]

unique_numbers = list(set(numbers))
unique_numbers.sort()

print("Second largest:", unique_numbers[-2])
```

**Output:**

```text
Second largest: 50
```

**Note:** This example assumes the list contains at least two distinct numbers.

---

# Part 2: Python Tuples

## 17. What is a Tuple?

**Definition:** A tuple is an ordered and immutable collection of elements in Python. It can store multiple values of different data types.

**Features of Tuples:**
- Ordered: Elements maintain their insertion order.
- Immutable: Elements cannot be modified after creation.
- Allows duplicates: Repeated values are permitted.
- Supports different data types.

**Syntax:**

```python
tuple_name = (element1, element2, element3)
```

**Example:**

```python
fruits = ("Apple", "Banana", "Mango")

print(fruits)
```

**Output:**

```text
('Apple', 'Banana', 'Mango')
```

## 18. Creating a Tuple

**Definition:** Tuples are generally created by placing elements inside parentheses `()` separated by commas.

**Example:**

```python
numbers = (10, 20, 30)
names = ("Priya", "Rahul", "Aman")
mixed = (10, "Python", 5.5, True)
empty = ()

print(numbers)
print(names)
print(mixed)
print(empty)
```

**Output:**

```text
(10, 20, 30)
('Priya', 'Rahul', 'Aman')
(10, 'Python', 5.5, True)
()
```

**Note:** To create a tuple with a single element, a trailing comma is necessary.

```python
single = (10,)

print(type(single))
```

**Output:**

```text
<class 'tuple'>
```

## 19. Accessing Tuple Elements

**Definition:** Tuple elements can be accessed using positive and negative indexing.

**Example:**

```python
fruits = ("Apple", "Banana", "Mango")

print(fruits[0])
print(fruits[1])
print(fruits[-1])
```

**Output:**

```text
Apple
Banana
Mango
```

## 20. Tuple Slicing

**Definition:** Tuple slicing extracts a portion of a tuple using start, stop, and step values.

**Example:**

```python
numbers = (10, 20, 30, 40, 50)

print(numbers[1:4])
print(numbers[:3])
print(numbers[::-1])
```

**Output:**

```text
(20, 30, 40)
(10, 20, 30)
(50, 40, 30, 20, 10)
```

## 21. Tuple Immutability

**Definition:** Tuples are immutable, meaning their individual elements cannot be changed, added, or removed after creation.

**Example:**

```python
fruits = ("Apple", "Banana", "Mango")

# This will produce an error
fruits[1] = "Orange"
```

**Output:**

```text
TypeError: 'tuple' object does not support item assignment
```

**Note:** A tuple containing a mutable object, such as a list, can still have that object's contents modified. Tuple immutability applies to its element references.

## 22. Common Tuple Methods

**Definition:** Tuples provide two main built-in methods for working with their elements.

| Method | Meaning |
|---|---|
| `count()` | Counts occurrences of an element |
| `index()` | Returns the index of the first matching element |

**Example:**

```python
numbers = (10, 20, 30, 20, 40)

print(numbers.count(20))
print(numbers.index(30))
```

**Output:**

```text
2
2
```

## 23. Tuple Packing and Unpacking

**Definition:** Tuple packing means combining multiple values into a single tuple. Tuple unpacking means assigning tuple elements to separate variables.

**Example 1: Tuple Packing**

```python
student = "Priya", 20, "BCA"

print(student)
```

**Output:**

```text
('Priya', 20, 'BCA')
```

**Example 2: Tuple Unpacking**

```python
student = ("Priya", 20, "BCA")

name, age, course = student

print(name)
print(age)
print(course)
```

**Output:**

```text
Priya
20
BCA
```

## 24. Iterating Through a Tuple

**Definition:** Iteration means accessing each tuple element one by one using a loop.

**Example:**

```python
fruits = ("Apple", "Banana", "Mango")

for fruit in fruits:
    print(fruit)
```

**Output:**

```text
Apple
Banana
Mango
```

## 25. Converting a List into a Tuple and Vice Versa

**Definition:** Python provides `list()` and `tuple()` functions to convert between lists and tuples.

**Example 1: List to Tuple**

```python
numbers = [10, 20, 30]

result = tuple(numbers)

print(result)
```

**Output:**

```text
(10, 20, 30)
```

**Example 2: Tuple to List**

```python
numbers = (10, 20, 30)

result = list(numbers)

print(result)
```

**Output:**

```text
[10, 20, 30]
```

## 26. Difference Between Lists and Tuples

| Lists | Tuples |
|---|---|
| Created using square brackets `[]`. | Created using parentheses `()`, or commas. |
| Mutable. | Immutable. |
| Elements can be added or removed. | Elements cannot be directly added or removed. |
| Provides many built-in methods. | Provides two main methods: `count()` and `index()`. |
| Suitable for collections that need modification. | Suitable for collections that should remain unchanged. |
| Generally has greater modification flexibility. | Can be useful for fixed collections of values. |

## Practice Questions

Try solving these questions yourself before checking other solutions.

### List Practice Questions

1. Create a list containing five numbers and print it.
2. Access the first and last elements of a list.
3. Find the length of a list using `len()`.
4. Add an element to a list using `append()`.
5. Insert an element at a specific position using `insert()`.
6. Remove an element using `remove()` and `pop()`.
7. Sort a list in ascending and descending order.
8. Find the largest and smallest elements in a list.
9. Calculate the sum and average of list elements.
10. Remove duplicate elements from a list.
11. Find the second-largest distinct number in a list.
12. Reverse a list without using the `reverse()` method.
13. Count how many times a particular element appears in a list.
14. Find the common elements between two lists.
15. Merge two lists into one list.

### Tuple Practice Questions

16. Create a tuple containing five elements and display it.
17. Access tuple elements using positive and negative indexing.
18. Find the length of a tuple.
19. Count the occurrences of an element using `count()`.
20. Find the index of an element using `index()`.
21. Reverse a tuple using slicing.
22. Convert a tuple into a list and modify an element.
23. Perform tuple packing and unpacking.
24. Check whether an element exists in a tuple.
25. Find the maximum and minimum elements in a tuple.

**End of Python Lists and Tuples Notes.**
