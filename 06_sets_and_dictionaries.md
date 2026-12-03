# Python Sets and Dictionaries

Python notes covering sets, set operations, set methods, dictionaries, accessing and modifying dictionary elements, dictionary methods, iteration, nested dictionaries, dictionary comprehension, and practical programming examples.

# Part 1: Python Sets

## 1. What is a Set?

**Definition:** A set is an unordered collection of unique elements in Python. It does not allow duplicate values and is useful for removing duplicates and performing mathematical set operations.

**Features of Sets:**
- Unordered: Elements do not have a guaranteed position or order.
- Mutable: Elements can be added or removed.
- No duplicates: Duplicate elements are automatically removed.
- Unindexed: Elements cannot be accessed using index positions.
- Supports mathematical operations such as union and intersection.

**Syntax:**

```python
set_name = {element1, element2, element3}
```

**Example:**

```python
fruits = {"Apple", "Banana", "Mango"}

print(fruits)
```

**Output (order may vary):**

```text
{'Apple', 'Banana', 'Mango'}
```

## 2. Creating a Set

**Definition:** Sets are created using curly braces `{}` or the `set()` constructor.

**Example:**

```python
numbers = {10, 20, 30, 40}
names = {"Priya", "Rahul", "Aman"}
mixed = {10, "Python", 5.5, True}
empty = set()

print(numbers)
print(names)
print(mixed)
print(empty)
```

**Output:** (The order of set elements may vary.)

```text
{10, 20, 30, 40}
{'Priya', 'Rahul', 'Aman'}
{True, 10, 'Python', 5.5}
set()
```

**Note:** An empty set must be created using `set()`. Empty curly braces `{}` create an empty dictionary.

## 3. Removing Duplicate Elements

**Definition:** Sets automatically remove duplicate values when they are created.

**Example:**

```python
numbers = {10, 20, 10, 30, 20, 40}

print(numbers)
```

**Output:** (Order may vary.)

```text
{10, 20, 30, 40}
```

## 4. Adding Elements to a Set

Python provides two common methods for adding elements to a set.

### a. add()

**Definition:** The `add()` method adds a single element to a set.

**Example:**

```python
numbers = {10, 20, 30}

numbers.add(40)

print(numbers)
```

**Output:** (Order may vary.)

```text
{10, 20, 30, 40}
```

### b. update()

**Definition:** The `update()` method adds multiple elements from an iterable to a set.

**Example:**

```python
numbers = {10, 20, 30}

numbers.update([40, 50, 60])

print(numbers)
```

**Output:** (Order may vary.)

```text
{10, 20, 30, 40, 50, 60}
```

## 5. Removing Elements from a Set

### a. remove()

**Definition:** The `remove()` method removes a specified element from a set. It raises a `KeyError` if the element does not exist.

**Example:**

```python
numbers = {10, 20, 30, 40}

numbers.remove(20)

print(numbers)
```

**Output:**

```text
{10, 30, 40}
```

### b. discard()

**Definition:** The `discard()` method removes a specified element if it exists. It does not raise an error if the element is missing.

**Example:**

```python
numbers = {10, 20, 30}

numbers.discard(40)

print(numbers)
```

**Output:**

```text
{10, 20, 30}
```

### c. pop()

**Definition:** The `pop()` method removes and returns an arbitrary element from a set.

**Example:**

```python
numbers = {10, 20, 30}

removed = numbers.pop()

print("Removed:", removed)
print(numbers)
```

**Output:** (The removed element may vary.)

```text
Removed: 10
{20, 30}
```

### d. clear()

**Definition:** The `clear()` method removes all elements from a set.

**Example:**

```python
numbers = {10, 20, 30}

numbers.clear()

print(numbers)
```

**Output:**

```text
set()
```

## 6. Set Operations

**Definition:** Set operations are mathematical operations used to compare and combine multiple sets.

Consider two sets:

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}
```

### a. Union

**Definition:** Union returns all unique elements present in either set.

**Operator:** `|`

**Method:** `union()`

**Example:**

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

print(A | B)
```

**Output:**

```text
{1, 2, 3, 4, 5, 6}
```

### b. Intersection

**Definition:** Intersection returns only the elements common to both sets.

**Operator:** `&`

**Method:** `intersection()`

**Example:**

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

print(A & B)
```

**Output:**

```text
{3, 4}
```

### c. Difference

**Definition:** Difference returns elements that exist in the first set but not in the second set.

**Operator:** `-`

**Method:** `difference()`

**Example:**

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

print(A - B)
print(B - A)
```

**Output:**

```text
{1, 2}
{5, 6}
```

### d. Symmetric Difference

**Definition:** Symmetric difference returns elements that exist in either set but not in both sets.

**Operator:** `^`

**Method:** `symmetric_difference()`

**Example:**

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

print(A ^ B)
```

**Output:**

```text
{1, 2, 5, 6}
```

## 7. Subset and Superset

**Definition:** Subset and superset methods are used to check the relationship between two sets.

- Subset: Every element of one set exists in another set.
- Superset: A set contains all elements of another set.

**Example:**

```python
A = {1, 2}
B = {1, 2, 3, 4}

print(A.issubset(B))
print(B.issuperset(A))
```

**Output:**

```text
True
True
```

## 8. Disjoint Sets

**Definition:** Two sets are disjoint if they have no common elements.

**Method:** `isdisjoint()`

**Example:**

```python
A = {1, 2, 3}
B = {4, 5, 6}

print(A.isdisjoint(B))
```

**Output:**

```text
True
```

## 9. Common Set Methods

| Method | Meaning |
|---|---|
| `add()` | Adds one element |
| `update()` | Adds multiple elements |
| `remove()` | Removes an element; raises an error if missing |
| `discard()` | Removes an element without an error if missing |
| `pop()` | Removes and returns an arbitrary element |
| `clear()` | Removes all elements |
| `union()` | Combines unique elements |
| `intersection()` | Returns common elements |
| `difference()` | Returns elements in the first set only |
| `symmetric_difference()` | Returns elements not common to both sets |
| `issubset()` | Checks whether a set is a subset |
| `issuperset()` | Checks whether a set is a superset |
| `isdisjoint()` | Checks whether two sets have no common elements |
| `copy()` | Creates a shallow copy |

## 10. Basic Program: Find Common Elements Between Two Lists

**Definition:** This program uses set intersection to find elements common to two lists.

**Code:**

```python
list1 = [10, 20, 30, 40]
list2 = [30, 40, 50, 60]

common = set(list1) & set(list2)

print("Common elements:", common)
```

**Output:**

```text
Common elements: {40, 30}
```

## 11. Basic Program: Remove Duplicates from a List

**Definition:** This program converts a list into a set to remove duplicate values.

**Code:**

```python
numbers = [10, 20, 10, 30, 20, 40]

unique = list(set(numbers))

print(unique)
```

**Output:** (Order may vary.)

```text
[40, 10, 20, 30]
```

**Note:** Converting a list to a set does not preserve the original order. Use a different approach if order matters.

---

# Part 2: Python Dictionaries

## 12. What is a Dictionary?

**Definition:** A dictionary is a mutable collection that stores data in key-value pairs. Each key is unique and is used to access its corresponding value.

**Features of Dictionaries:**
- Stores data in key-value pairs.
- Mutable: Values can be added, modified, or removed.
- Keys must be unique.
- Keys must be hashable, while values can be of different data types.
- Maintains insertion order in modern Python.

**Syntax:**

```python
dictionary_name = {
    "key1": "value1",
    "key2": "value2"
}
```

**Example:**

```python
student = {
    "name": "Priya",
    "age": 20,
    "course": "BCA"
}

print(student)
```

**Output:**

```text
{'name': 'Priya', 'age': 20, 'course': 'BCA'}
```

## 13. Creating a Dictionary

**Definition:** Dictionaries are created using curly braces `{}` with key-value pairs separated by commas.

**Example:**

```python
student = {
    "name": "Priya",
    "age": 20,
    "marks": 85.5,
    "is_student": True
}

empty = {}

print(student)
print(empty)
```

**Output:**

```text
{'name': 'Priya', 'age': 20, 'marks': 85.5, 'is_student': True}
{}
```

## 14. Accessing Dictionary Values

**Definition:** Dictionary values can be accessed using their corresponding keys.

**Example:**

```python
student = {
    "name": "Priya",
    "age": 20,
    "course": "BCA"
}

print(student["name"])
print(student["age"])
```

**Output:**

```text
Priya
20
```

**Note:** Accessing a missing key using square brackets raises a `KeyError`.

## 15. Using the get() Method

**Definition:** The `get()` method returns the value associated with a specified key. If the key does not exist, it returns `None` or a specified default value.

**Example:**

```python
student = {
    "name": "Priya",
    "age": 20
}

print(student.get("name"))
print(student.get("marks"))
print(student.get("marks", 0))
```

**Output:**

```text
Priya
None
0
```

## 16. Adding and Updating Dictionary Elements

**Definition:** Dictionary elements can be added or modified by assigning a value to a key.

**Example:**

```python
student = {
    "name": "Priya",
    "age": 20
}

student["course"] = "BCA"
student["age"] = 21

print(student)
```

**Output:**

```text
{'name': 'Priya', 'age': 21, 'course': 'BCA'}
```

## 17. Removing Dictionary Elements

### a. pop()

**Definition:** The `pop()` method removes the specified key and returns its value.

**Example:**

```python
student = {
    "name": "Priya",
    "age": 20,
    "course": "BCA"
}

student.pop("age")

print(student)
```

**Output:**

```text
{'name': 'Priya', 'course': 'BCA'}
```

### b. popitem()

**Definition:** The `popitem()` method removes and returns the last inserted key-value pair.

**Example:**

```python
student = {
    "name": "Priya",
    "age": 20,
    "course": "BCA"
}

removed = student.popitem()

print(removed)
print(student)
```

**Output:**

```text
('course', 'BCA')
{'name': 'Priya', 'age': 20}
```

### c. del

**Definition:** The `del` statement removes a specified key-value pair from a dictionary.

**Example:**

```python
student = {
    "name": "Priya",
    "age": 20
}

del student["age"]

print(student)
```

**Output:**

```text
{'name': 'Priya'}
```

### d. clear()

**Definition:** The `clear()` method removes all key-value pairs from a dictionary.

**Example:**

```python
student = {
    "name": "Priya",
    "age": 20
}

student.clear()

print(student)
```

**Output:**

```text
{}
```

## 18. Common Dictionary Methods

| Method | Meaning |
|---|---|
| `get()` | Returns the value of a key |
| `keys()` | Returns all dictionary keys |
| `values()` | Returns all dictionary values |
| `items()` | Returns key-value pairs |
| `update()` | Adds or updates key-value pairs |
| `pop()` | Removes a specified key |
| `popitem()` | Removes the last inserted pair |
| `clear()` | Removes all elements |
| `copy()` | Creates a shallow copy |
| `setdefault()` | Returns a value or inserts a default value if the key is missing |

**Example:**

```python
student = {
    "name": "Priya",
    "age": 20,
    "course": "BCA"
}

print(student.keys())
print(student.values())
print(student.items())
```

**Output:**

```text
dict_keys(['name', 'age', 'course'])
dict_values(['Priya', 20, 'BCA'])
dict_items([('name', 'Priya'), ('age', 20), ('course', 'BCA')])
```

## 19. Iterating Through a Dictionary

**Definition:** Iteration means accessing dictionary keys, values, or key-value pairs one by one using loops.

**Example 1: Iterating Through Keys**

```python
student = {
    "name": "Priya",
    "age": 20,
    "course": "BCA"
}

for key in student:
    print(key)
```

**Output:**

```text
name
age
course
```

**Example 2: Iterating Through Values**

```python
student = {
    "name": "Priya",
    "age": 20,
    "course": "BCA"
}

for value in student.values():
    print(value)
```

**Output:**

```text
Priya
20
BCA
```

**Example 3: Iterating Through Key-Value Pairs**

```python
student = {
    "name": "Priya",
    "age": 20,
    "course": "BCA"
}

for key, value in student.items():
    print(key, ":", value)
```

**Output:**

```text
name : Priya
age : 20
course : BCA
```

## 20. Checking Whether a Key Exists

**Definition:** The `in` operator checks whether a specified key exists in a dictionary.

**Example:**

```python
student = {
    "name": "Priya",
    "age": 20
}

if "name" in student:
    print("Key exists")
else:
    print("Key does not exist")
```

**Output:**

```text
Key exists
```

## 21. Nested Dictionaries

**Definition:** A nested dictionary is a dictionary containing one or more dictionaries as its values.

**Example:**

```python
students = {
    "student1": {
        "name": "Priya",
        "age": 20
    },
    "student2": {
        "name": "Rahul",
        "age": 21
    }
}

print(students["student1"]["name"])
print(students["student2"]["age"])
```

**Output:**

```text
Priya
21
```

## 22. Dictionary Comprehension

**Definition:** Dictionary comprehension is a short and convenient way to create dictionaries using a single expression.

**Syntax:**

```python
{key: value for item in iterable}
```

**Example:**

```python
squares = {x: x**2 for x in range(1, 6)}

print(squares)
```

**Output:**

```text
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

## 23. Merging Two Dictionaries

**Definition:** Dictionaries can be merged using the `update()` method or the `|` operator in Python 3.9 and later.

**Example:**

```python
dict1 = {"name": "Priya", "age": 20}
dict2 = {"course": "BCA", "city": "Mumbai"}

dict1.update(dict2)

print(dict1)
```

**Output:**

```text
{'name': 'Priya', 'age': 20, 'course': 'BCA', 'city': 'Mumbai'}
```

**Note:** If both dictionaries contain the same key, the value from the second dictionary replaces the existing value when using `update()` or the `|` operator.

## 24. Basic Program: Count Frequency of Elements Using a Dictionary

**Definition:** This program counts how many times each element appears in a list using a dictionary.

**Code:**

```python
numbers = [10, 20, 10, 30, 20, 10]

frequency = {}

for number in numbers:
    frequency[number] = frequency.get(number, 0) + 1

print(frequency)
```

**Output:**

```text
{10: 3, 20: 2, 30: 1}
```

## 25. Basic Program: Count Word Frequency

**Definition:** This program counts the frequency of each word in a sentence using a dictionary.

**Code:**

```python
sentence = "python is easy and python is powerful"

words = sentence.split()

frequency = {}

for word in words:
    frequency[word] = frequency.get(word, 0) + 1

print(frequency)
```

**Output:**

```text
{'python': 2, 'is': 2, 'easy': 1, 'and': 1, 'powerful': 1}
```

## 26. Basic Program: Create a Student Marks Dictionary

**Definition:** This program stores student names and their marks in a dictionary.

**Code:**

```python
students = {
    "Priya": 85,
    "Rahul": 90,
    "Aman": 78
}

for name, marks in students.items():
    print(name, ":", marks)
```

**Output:**

```text
Priya : 85
Rahul : 90
Aman : 78
```

## 27. Basic Program: Find the Key with the Highest Value

**Definition:** This program finds the dictionary key associated with the highest numerical value using the `max()` function.

**Code:**

```python
marks = {
    "Priya": 85,
    "Rahul": 90,
    "Aman": 78
}

topper = max(marks, key=marks.get)

print("Highest scorer:", topper)
print("Marks:", marks[topper])
```

**Output:**

```text
Highest scorer: Rahul
Marks: 90
```

---

## Difference Between Sets and Dictionaries

| Sets | Dictionaries |
|---|---|
| Store unique elements. | Store key-value pairs. |
| Created using `{}` with values. | Created using `{}` with key-value pairs. |
| Do not support indexing. | Values are accessed using keys. |
| Duplicate elements are not allowed. | Duplicate keys are not allowed. |
| Mutable collection. | Mutable collection. |
| Empty set uses `set()`. | Empty dictionary uses `{}`. |

## Practice Questions

Try solving these questions yourself before checking other solutions.

### Set Practice Questions

1. Create a set containing five different numbers.
2. Create a set with duplicate values and observe the output.
3. Add an element using `add()`.
4. Add multiple elements using `update()`.
5. Remove an element using `remove()` and `discard()`.
6. Find the union of two sets.
7. Find the intersection of two sets.
8. Find the difference between two sets.
9. Find the symmetric difference between two sets.
10. Check whether one set is a subset of another.
11. Check whether two sets are disjoint.
12. Remove duplicates from a list using a set.
13. Find common elements between two lists using sets.

### Dictionary Practice Questions

14. Create a dictionary containing student details such as name, age, and course.
15. Access dictionary values using keys.
16. Add a new key-value pair to a dictionary.
17. Update an existing dictionary value.
18. Remove a key using `pop()` and `del`.
19. Display all dictionary keys and values.
20. Iterate through a dictionary using a for loop.
21. Check whether a particular key exists in a dictionary.
22. Merge two dictionaries.
23. Create a nested dictionary containing multiple student records.
24. Count the frequency of each character in a string using a dictionary.
25. Count the frequency of each word in a sentence.
26. Find the key with the highest value in a dictionary.
27. Create a dictionary using dictionary comprehension.
28. Create a simple student marks management program using dictionaries.

**End of Python Sets and Dictionaries Notes.**
