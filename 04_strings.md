# Python Strings

Python notes covering string creation, indexing, slicing, string methods, formatting, escape characters, and practical string manipulation programs.

## 1. What are Strings?

**Definition:** A string is a sequence of characters enclosed within single quotes, double quotes, or triple quotes. Strings are used to store and manipulate text in Python.

**Example:**

```python
name = "Priya"
language = 'Python'
message = """Welcome to Python Programming"""

print(name)
print(language)
print(message)
```

**Output:**

```text
Priya
Python
Welcome to Python Programming
```

## 2. Creating Strings

**Definition:** Strings can be created using single quotes, double quotes, or triple quotes.

**Example:**

```python
a = 'Hello'
b = "Python"
c = """This is a
multiline string."""

print(a)
print(b)
print(c)
```

**Output:**

```text
Hello
Python
This is a
multiline string.
```

## 3. String Indexing

**Definition:** String indexing is used to access individual characters from a string using their position.

Python supports two types of indexing:

- Positive indexing: Starts from 0 (left to right).
- Negative indexing: Starts from -1 (right to left).

**Example:**

```python
word = "Python"

print(word[0])
print(word[2])
print(word[-1])
print(word[-2])
```

**Output:**

```text
P
t
n
o
```

**Explanation:**

| Character | Positive Index | Negative Index |
|---|---:|---:|
| P | 0 | -6 |
| y | 1 | -5 |
| t | 2 | -4 |
| h | 3 | -3 |
| o | 4 | -2 |
| n | 5 | -1 |

## 4. String Slicing

**Definition:** String slicing is used to extract a portion of a string by specifying a starting index, ending index, and optional step value.

**Syntax:**

```python
string[start:stop:step]
```

- Start: Index where slicing begins.
- Stop: Index where slicing ends (excluded).
- Step: Number of positions to move.

**Example 1: Basic slicing**

```python
word = "Python"

print(word[0:3])
print(word[2:5])
print(word[:4])
print(word[2:])
```

**Output:**

```text
Pyt
tho
Pyth
thon
```

**Example 2: Reverse a string using slicing**

```python
word = "Python"

print(word[::-1])
```

**Output:**

```text
nohtyP
```

## 5. Strings are Immutable

**Definition:** Strings are immutable in Python, meaning their individual characters cannot be changed after the string is created.

**Example:**

```python
word = "Python"

# This will produce an error
word[0] = "J"
```

**Output:**

```text
TypeError: 'str' object does not support item assignment
```

**Correct approach:**

```python
word = "Python"
word = "J" + word[1:]

print(word)
```

**Output:**

```text
Jython
```

## 6. Common String Methods

**Definition:** String methods are built-in functions used to perform operations on strings, such as changing case, removing spaces, and replacing characters.

| Method | Meaning | Example |
|---|---|---|
| `upper()` | Converts to uppercase | `"hello".upper()` |
| `lower()` | Converts to lowercase | `"HELLO".lower()` |
| `capitalize()` | Capitalizes the first character | `"python".capitalize()` |
| `title()` | Capitalizes the first character of each word | `"hello world".title()` |
| `strip()` | Removes leading and trailing whitespace | `" hi ".strip()` |
| `lstrip()` | Removes leading whitespace | `" hi".lstrip()` |
| `rstrip()` | Removes trailing whitespace | `"hi ".rstrip()` |
| `replace()` | Replaces part of a string | `"hello".replace("h", "y")` |
| `find()` | Returns the first matching position or -1 | `"python".find("t")` |
| `count()` | Counts occurrences | `"banana".count("a")` |
| `startswith()` | Checks the beginning of a string | `"python".startswith("py")` |
| `endswith()` | Checks the ending of a string | `"python".endswith("on")` |
| `split()` | Splits a string into a list | `"a b".split()` |
| `join()` | Joins elements into a string | `"-".join(["a", "b"])` |

**Example:**

```python
text = "  hello python  "

print(text.upper())
print(text.lower())
print(text.strip())
print(text.replace("python", "world"))
```

**Output:**

```text
  HELLO PYTHON
  hello python
hello python
  hello world
```

## 7. String Concatenation

**Definition:** String concatenation means joining two or more strings using the `+` operator.

**Example:**

```python
first_name = "Priya"
last_name = "Yadav"

full_name = first_name + " " + last_name

print(full_name)
```

**Output:**

```text
Priya Yadav
```

## 8. String Repetition

**Definition:** String repetition means repeating a string multiple times using the `*` operator.

**Example:**

```python
word = "Python "

print(word * 3)
```

**Output:**

```text
Python Python Python
```

## 9. String Formatting

**Definition:** String formatting is used to insert variables or values into a string.

Common methods include:

- f-strings
- `format()` method
- `%` formatting

**Example 1: Using f-strings**

```python
name = "Priya"
age = 20

print(f"My name is {name} and I am {age} years old.")
```

**Output:**

```text
My name is Priya and I am 20 years old.
```

**Example 2: Using format()**

```python
name = "Priya"
language = "Python"

print("I am learning {} programming.".format(language))
```

**Output:**

```text
I am learning Python programming.
```

**Example 3: Using % formatting**

```python
name = "Priya"
age = 20

print("My name is %s and I am %d years old." % (name, age))
```

**Output:**

```text
My name is Priya and I am 20 years old.
```

## 10. Escape Characters

**Definition:** Escape characters are special characters that begin with a backslash (`\`) and are used to represent certain formatting or special characters inside strings.

| Escape Character | Meaning |
|---|---|
| `\n` | New line |
| `\t` | Horizontal tab |
| `\\` | Backslash |
| `\'` | Single quote |
| `\"` | Double quote |

**Example:**

```python
print("Hello\nPython")
print("Name:\tPriya")
print("It's a beautiful day")
```

**Output:**

```text
Hello
Python
Name:   Priya
It's a beautiful day
```

## 11. Membership Operators in Strings

**Definition:** Membership operators are used to check whether a character or substring exists within a string.

Python provides two membership operators:

- `in`: Returns True if the value exists.
- `not in`: Returns True if the value does not exist.

**Example:**

```python
text = "Python Programming"

print("Python" in text)
print("Java" in text)
print("Java" not in text)
```

**Output:**

```text
True
False
True
```

## 12. Basic Program: Reverse a String

**Definition:** This program reverses a string using slicing.

**Code:**

```python
text = "Python"

reverse = text[::-1]

print("Reversed string:", reverse)
```

**Output:**

```text
Reversed string: nohtyP
```

## 13. Basic Program: Check Palindrome String

**Definition:** A palindrome string is a word or text that reads the same forward and backward.

**Code:**

```python
text = "madam"

if text == text[::-1]:
    print("Palindrome")
else:
    print("Not a palindrome")
```

**Output:**

```text
Palindrome
```

## 14. Basic Program: Count Vowels in a String

**Definition:** This program counts the number of vowels (a, e, i, o, u) in a given string.

**Code:**

```python
text = "Python Programming"
vowels = "aeiouAEIOU"

count = 0

for char in text:
    if char in vowels:
        count += 1

print("Number of vowels:", count)
```

**Output:**

```text
Number of vowels: 4
```

## 15. Basic Program: Count Characters in a String

**Definition:** This program counts the total number of characters in a string using the `len()` function.

**Code:**

```python
text = "Hello Python"

print("Total characters:", len(text))
```

**Output:**

```text
Total characters: 12
```

**Note:** Spaces are also counted as characters.

## 16. Basic Program: Count Words in a String

**Definition:** This program counts the number of words in a sentence using the `split()` method.

**Code:**

```python
sentence = "Python is easy to learn"

words = sentence.split()

print("Total words:", len(words))
```

**Output:**

```text
Total words: 5
```

## 17. Basic Program: Count Frequency of a Character

**Definition:** This program counts how many times a particular character appears in a string.

**Code:**

```python
text = "banana"

character = "a"

count = text.count(character)

print("Character frequency:", count)
```

**Output:**

```text
Character frequency: 3
```

## 18. Basic Program: Remove Spaces from a String

**Definition:** This program removes all space characters from a string using the `replace()` method.

**Code:**

```python
text = "Python Programming is Easy"

result = text.replace(" ", "")

print(result)
```

**Output:**

```text
PythonProgrammingisEasy
```

## 19. Basic Program: Check Whether a String Contains Only Digits

**Definition:** The `isdigit()` method checks whether all characters in a string are digits.

**Code:**

```python
text = "12345"

if text.isdigit():
    print("Contains only digits")
else:
    print("Contains other characters")
```

**Output:**

```text
Contains only digits
```

## 20. Basic Program: Convert First Letter of Each Word to Uppercase

**Definition:** The `title()` method converts the first character of each word to uppercase.

**Code:**

```python
text = "python programming language"

result = text.title()

print(result)
```

**Output:**

```text
Python Programming Language
```

## Practice Questions

Try solving these questions yourself before checking other solutions.

1. Create a string containing your name and print it.
2. Find the length of a given string.
3. Access the first and last characters of a string using indexing.
4. Reverse a string using slicing.
5. Check whether a given string is a palindrome.
6. Count the number of vowels and consonants in a string.
7. Convert a string into uppercase and lowercase.
8. Count the number of words in a sentence.
9. Find how many times a particular character appears in a string.
10. Remove all spaces from a given string.
11. Replace a particular word in a sentence with another word.
12. Check whether a string contains only alphabets.
13. Check whether a string contains only digits.
14. Find the first occurrence of a character in a string.
15. Count uppercase letters and lowercase letters in a string.
16. Check whether two strings are anagrams of each other.
17. Find the longest word in a sentence.
18. Remove duplicate characters from a string while preserving their original order.
19. Count the frequency of every character in a string.
20. Check whether a string is a palindrome, ignoring spaces and letter case.

**End of Python Strings Notes.**
