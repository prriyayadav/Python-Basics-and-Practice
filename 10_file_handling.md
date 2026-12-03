# Python File Handling

Python notes covering file handling, opening and closing files, file modes, reading, writing, appending, the `with` statement, file methods, working with CSV and JSON files, and practical programs.

## 1. What is File Handling?

**Definition:** File handling is a process in Python used to create, read, write, update, and manage files stored on a computer.

File handling helps us:
- Store data permanently.
- Read information from existing files.
- Update or modify stored information.
- Manage large amounts of data.
- Work with external data sources.

Python supports different file formats, including:
- `.txt` — Text files.
- `.csv` — Comma-separated values.
- `.json` — JavaScript Object Notation.
- `.py` — Python files.

## 2. Opening a File

**Definition:** The `open()` function is used to open a file for reading, writing, or other file operations.

**Syntax:**

```python
file = open("filename.txt", "mode")
```

Here:
- `filename.txt` is the name or path of the file.
- `mode` specifies the operation to perform.

**Example:**

```python
file = open("data.txt", "r")

print(file.read())

file.close()
```

This opens `data.txt` in read mode, displays its contents, and closes the file.

## 3. File Opening Modes

Python provides different file modes depending on the operation.

| Mode | Description |
|---|---|
| `r` | Opens a file for reading. File must exist. |
| `w` | Opens a file for writing. Creates it if it does not exist and overwrites existing content. |
| `a` | Opens a file for appending. Adds content at the end. Creates the file if it does not exist. |
| `x` | Creates a new file. Raises an error if the file already exists. |
| `r+` | Opens a file for reading and writing. File must exist. |
| `w+` | Opens a file for reading and writing. Overwrites existing content or creates a new file. |
| `a+` | Opens a file for reading and appending. Creates it if it does not exist. |

**Note:** Text mode is the default. Add `b` for binary mode, such as `rb` or `wb`, when working with non-text files.

## 4. Reading a File

Python provides different methods to read file contents.

### A. read()

**Definition:** The `read()` method reads the contents of a file and returns them as a string.

**Example:**

```python
file = open("data.txt", "r")

content = file.read()

print(content)

file.close()
```

**Output:** Displays the complete contents of `data.txt`.

You can also specify the number of characters to read.

```python
file = open("data.txt", "r")

print(file.read(5))

file.close()
```

This reads the first five characters.

### B. readline()

**Definition:** The `readline()` method reads one line from a file at a time.

**Example:**

```python
file = open("data.txt", "r")

print(file.readline())

file.close()
```

This displays the first line of the file.

### C. readlines()

**Definition:** The `readlines()` method reads all remaining lines and returns them as a list of strings.

**Example:**

```python
file = open("data.txt", "r")

lines = file.readlines()

print(lines)

file.close()
```

**Example output for a file containing three lines:**

```text
['Hello Python\n', 'Learning File Handling\n', 'Practice Daily']
```

## 5. Writing to a File

**Definition:** The `write()` method writes text into a file.

When using `w` mode, existing content is overwritten.

**Example:**

```python
file = open("data.txt", "w")

file.write("Hello Python!")

file.close()
```

**File content:**

```text
Hello Python!
```

### Writing Multiple Lines

The `\n` escape character is used to move text to a new line.

```python
file = open("data.txt", "w")

file.write("Hello Python\n")
file.write("Learning File Handling\n")
file.write("Practice Daily")

file.close()
```

**File content:**

```text
Hello Python
Learning File Handling
Practice Daily
```

## 6. Appending to a File

**Definition:** Appending means adding new content to the end of an existing file without deleting its previous content.

The `a` mode is used for appending.

**Example:**

```python
file = open("data.txt", "a")

file.write("\nPython is interesting!")

file.close()
```

**File content after appending:**

```text
Hello Python
Learning File Handling
Practice Daily
Python is interesting!
```

## 7. Creating a New File

The `x` mode is used to create a new file.

**Example:**

```python
file = open("newfile.txt", "x")

file.write("This is a new file.")

file.close()
```

**Important:** If the file already exists, Python raises a `FileExistsError`.

## 8. Closing a File

**Definition:** The `close()` method closes an opened file and releases the associated resources.

**Example:**

```python
file = open("data.txt", "r")

print(file.read())

file.close()
```

**Why close a file?**
- Releases system resources.
- Helps ensure buffered data is written.
- Prevents unnecessary open file handles.

## 9. The with Statement

**Definition:** The `with` statement is used to manage files automatically. It closes the file when the block finishes, even if an exception occurs.

It is generally the recommended way to work with files.

**Syntax:**

```python
with open("filename.txt", "mode") as file:
    # File operations
```

**Example:**

```python
with open("data.txt", "r") as file:
    content = file.read()
    print(content)
```

There is no need to manually call `close()`.

### Writing Using with

```python
with open("data.txt", "w") as file:
    file.write("Learning Python File Handling")
```

## 10. File Methods

Some commonly used file methods are:

| Method | Description |
|---|---|
| `read()` | Reads file contents. |
| `readline()` | Reads one line. |
| `readlines()` | Reads remaining lines into a list. |
| `write()` | Writes a string to a file. |
| `writelines()` | Writes multiple strings from an iterable. |
| `close()` | Closes the file. |
| `tell()` | Returns the current file position. |
| `seek()` | Changes the current file position. |
| `flush()` | Flushes buffered data to the underlying stream. |

### Example: tell() and seek()

**Definition:**
- `tell()` returns the current position in a file.
- `seek()` moves the file position to a specified location.

```python
with open("data.txt", "r") as file:
    print(file.read(5))

    print("Position:", file.tell())

    file.seek(0)

    print(file.read(5))
```

**Output if the file begins with `Hello Python`:**

```text
Hello
Position: 5
Hello
```

## 11. Checking Whether a File Exists

Python's `os` module provides the `path.exists()` method to check whether a file or directory exists.

**Example:**

```python
import os

if os.path.exists("data.txt"):
    print("File exists")
else:
    print("File does not exist")
```

**Output if the file exists:**

```text
File exists
```

## 12. Deleting a File

Python's `os` module provides the `remove()` function to delete a file.

**Example:**

```python
import os

if os.path.exists("data.txt"):
    os.remove("data.txt")
    print("File deleted")
else:
    print("File not found")
```

**Output if the file exists:**

```text
File deleted
```

**Important:** Be careful when deleting files because the operation removes the file from its location.

## 13. Working with CSV Files

**Definition:** CSV stands for Comma-Separated Values. It is a file format used to store tabular data in rows and columns.

Python provides the built-in `csv` module to read and write CSV files.

### A. Writing a CSV File

```python
import csv

data = [
    ["Name", "Age", "Course"],
    ["Priya", 20, "BCA"],
    ["Amit", 21, "BCA"]
]

with open("students.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerows(data)
```

**File content:**

```text
Name,Age,Course
Priya,20,BCA
Amit,21,BCA
```

### B. Reading a CSV File

```python
import csv

with open("students.csv", "r") as file:
    reader = csv.reader(file)

    for row in reader:
        print(row)
```

**Output:**

```text
['Name', 'Age', 'Course']
['Priya', '20', 'BCA']
['Amit', '21', 'BCA']
```

## 14. Working with JSON Files

**Definition:** JSON stands for JavaScript Object Notation. It is a lightweight data format commonly used to store and exchange structured information.

Python provides the built-in `json` module to work with JSON data.

### A. Writing JSON Data

```python
import json

student = {
    "name": "Priya",
    "age": 20,
    "course": "BCA"
}

with open("student.json", "w") as file:
    json.dump(student, file, indent=4)
```

**File content:**

```json
{
    "name": "Priya",
    "age": 20,
    "course": "BCA"
}
```

### B. Reading JSON Data

```python
import json

with open("student.json", "r") as file:
    data = json.load(file)

print(data)
print(data["name"])
```

**Output:**

```text
{'name': 'Priya', 'age': 20, 'course': 'BCA'}
Priya
```

**Important difference:**

| Function | Purpose |
|---|---|
| `json.dump()` | Writes Python data into a JSON file. |
| `json.load()` | Reads JSON data from a file. |
| `json.dumps()` | Converts Python data into a JSON string. |
| `json.loads()` | Converts a JSON string into Python data. |

## 15. Binary File Handling

**Definition:** Binary file handling is used to read and write files that contain binary data rather than ordinary text.

Examples include:
- Images.
- Audio files.
- Videos.
- PDF documents.

Common modes include `rb` for reading binary data and `wb` for writing binary data.

**Example:**

```python
with open("image.jpg", "rb") as file:
    data = file.read()

print("Binary data read successfully")
```

This reads the image as bytes.

## 16. Practical Python Programs Using File Handling

### Program 1: Create and Read a Text File

```python
with open("message.txt", "w") as file:
    file.write("Welcome to Python!")

with open("message.txt", "r") as file:
    print(file.read())
```

**Output:**

```text
Welcome to Python!
```

### Program 2: Count the Number of Lines

```python
with open("data.txt", "r") as file:
    lines = file.readlines()

print("Number of lines:", len(lines))
```

### Program 3: Count Words in a File

```python
with open("data.txt", "r") as file:
    content = file.read()

words = content.split()

print("Total words:", len(words))
```

### Program 4: Count Characters in a File

```python
with open("data.txt", "r") as file:
    content = file.read()

print("Total characters:", len(content))
```

This counts all characters, including spaces and newline characters.

### Program 5: Copy Contents from One File to Another

```python
with open("source.txt", "r") as source:
    content = source.read()

with open("destination.txt", "w") as destination:
    destination.write(content)

print("File copied successfully")
```

### Program 6: Search for a Word in a File

```python
word = "Python"

with open("data.txt", "r") as file:
    content = file.read()

if word.lower() in content.lower():
    print("Word found")
else:
    print("Word not found")
```

### Program 7: Handle a Missing File

```python
try:
    with open("unknown.txt", "r") as file:
        print(file.read())

except FileNotFoundError:
    print("File does not exist")
```

## 17. Practice Questions

Try solving these programs yourself:

1. Create a text file and write your name into it.
2. Read and display the contents of a text file.
3. Append a new line to an existing file.
4. Count the total number of lines in a file.
5. Count the total number of words in a file.
6. Count the number of characters in a file.
7. Copy the contents of one file into another.
8. Search for a specific word inside a file.
9. Write a program to handle `FileNotFoundError`.
10. Create a CSV file containing student names and marks.
11. Read a CSV file and display all its rows.
12. Create a JSON file containing student information.
13. Read JSON data and display a specific value.
14. Check whether a file exists using the `os` module.
15. Write a program to delete a file after checking whether it exists.

## 18. Key Points to Remember

- File handling is used to create, read, write, and manage files.
- `open()` opens a file.
- `read()` reads file contents.
- `readline()` reads one line.
- `readlines()` reads lines into a list.
- `write()` writes content into a file.
- `w` mode overwrites existing content.
- `a` mode adds content at the end.
- `close()` closes an opened file.
- `with` automatically manages file closing.
- `seek()` changes the file position.
- `tell()` returns the current file position.
- The `os` module helps manage files and directories.
- The `csv` module works with CSV files.
- The `json` module works with JSON data.
- Binary mode is used for files such as images, audio, and PDFs.

---

**End of Python File Handling Notes**
