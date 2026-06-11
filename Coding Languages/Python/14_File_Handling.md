# 14 - File Handling

## What is File Handling?

File handling allows you to **read from** and **write to** files on your computer. This is essential for saving data, reading configurations, and processing text files.

```mermaid
flowchart LR
    A["Python Program"] -->|"open()"| B["File on Disk"]
    B -->|"read()"| A
    A -->|"write()"| B
    A -->|"close()"| C["File Closed"]
```

---

## Opening Files

Use the `open()` function to open a file.

```python
# Syntax: open(filename, mode)
file = open("example.txt", "r")  # open for reading
# ... do something with the file
file.close()  # always close the file!
```

### File Modes

| Mode  | Description                                      |
|-------|--------------------------------------------------|
| `"r"` | **Read** (default) — file must exist             |
| `"w"` | **Write** — creates file or overwrites existing  |
| `"a"` | **Append** — adds to end of file                 |
| `"x"` | **Create** — creates file, error if exists       |
| `"r+"` | **Read + Write**                                |
| `"b"` | **Binary mode** — add to other modes (`"rb"`)   |
| `"t"` | **Text mode** (default) — add to modes (`"rt"`) |

---

## The `with` Statement (Best Practice)

Always use `with` — it **automatically closes** the file, even if an error occurs.

```python
# ✅ Recommended — auto-closes the file
with open("example.txt", "r") as file:
    content = file.read()
    print(content)
# File is automatically closed here

# ❌ Manual way — you might forget to close
file = open("example.txt", "r")
content = file.read()
file.close()  # easy to forget!
```

---

## Reading Files

### `read()` — Read Entire File

```python
with open("example.txt", "r") as file:
    content = file.read()
    print(content)
```

### `read(n)` — Read First n Characters

```python
with open("example.txt", "r") as file:
    first_10 = file.read(10)
    print(first_10)
```

### `readline()` — Read One Line

```python
with open("example.txt", "r") as file:
    line1 = file.readline()    # first line
    line2 = file.readline()    # second line
    print(line1)
    print(line2)
```

### `readlines()` — Read All Lines as a List

```python
with open("example.txt", "r") as file:
    lines = file.readlines()
    print(lines)  # ['Line 1\n', 'Line 2\n', 'Line 3\n']
```

### Loop Through Lines (Most Efficient)

```python
with open("example.txt", "r") as file:
    for line in file:
        print(line.strip())  # strip() removes \n
```

```mermaid
flowchart TD
    A["Reading Methods"] --> B["read()\nEntire file as string"]
    A --> C["readline()\nOne line at a time"]
    A --> D["readlines()\nAll lines as a list"]
    A --> E["for line in file\nLoop line by line"]
```

---

## Writing Files

### `write()` — Write Text

```python
# "w" mode — creates file or OVERWRITES existing content!
with open("output.txt", "w") as file:
    file.write("Hello, World!\n")
    file.write("This is line 2.\n")
```

### `writelines()` — Write Multiple Lines

```python
lines = ["Line 1\n", "Line 2\n", "Line 3\n"]

with open("output.txt", "w") as file:
    file.writelines(lines)
```

### Appending to a File

```python
# "a" mode — adds to end, doesn't overwrite
with open("output.txt", "a") as file:
    file.write("This is appended.\n")
```

---

## Practical File Operations

### Copy a File

```python
with open("source.txt", "r") as src:
    content = src.read()

with open("copy.txt", "w") as dst:
    dst.write(content)
```

### Count Lines, Words, Characters

```python
with open("example.txt", "r") as file:
    content = file.read()
    lines = content.split("\n")
    words = content.split()
    
    print(f"Lines: {len(lines)}")
    print(f"Words: {len(words)}")
    print(f"Characters: {len(content)}")
```

### Search in a File

```python
search_word = "Python"

with open("example.txt", "r") as file:
    for line_num, line in enumerate(file, 1):
        if search_word in line:
            print(f"Found at line {line_num}: {line.strip()}")
```

---

## Working with File Paths

```python
import os

# Check if file exists
if os.path.exists("example.txt"):
    print("File exists")

# Get file size
size = os.path.getsize("example.txt")
print(f"Size: {size} bytes")

# Get file extension
filename = "document.pdf"
name, ext = os.path.splitext(filename)
print(f"Name: {name}, Extension: {ext}")  # Name: document, Extension: .pdf

# Join paths (works on all OS)
path = os.path.join("folder", "subfolder", "file.txt")
print(path)  # folder/subfolder/file.txt (or folder\subfolder\file.txt on Windows)
```

### Using `pathlib` (Modern Approach)

```python
from pathlib import Path

# Create path object
p = Path("example.txt")

print(p.exists())      # True/False
print(p.is_file())     # True if it's a file
print(p.is_dir())      # True if it's a directory
print(p.suffix)        # .txt
print(p.stem)          # example
print(p.name)          # example.txt
print(p.parent)        # . (current directory)

# Read file content
content = Path("example.txt").read_text()

# Write file content
Path("output.txt").write_text("Hello, World!")

# List files in a directory
for file in Path(".").iterdir():
    print(file)

# Find specific files
for py_file in Path(".").glob("*.py"):
    print(py_file)
```

---

## Working with CSV Files

```python
import csv

# Writing CSV
with open("students.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerow(["Name", "Age", "Grade"])    # header
    writer.writerow(["Alice", 25, "A"])
    writer.writerow(["Bob", 22, "B"])
    writer.writerow(["Charlie", 23, "A"])

# Reading CSV
with open("students.csv", "r") as file:
    reader = csv.reader(file)
    header = next(reader)  # skip header
    for row in reader:
        print(f"Name: {row[0]}, Age: {row[1]}, Grade: {row[2]}")

# Using DictReader (easier!)
with open("students.csv", "r") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(f"Name: {row['Name']}, Grade: {row['Grade']}")
```

---

## Working with JSON Files

```python
import json

# Writing JSON
data = {
    "students": [
        {"name": "Alice", "age": 25},
        {"name": "Bob", "age": 22}
    ]
}

with open("data.json", "w") as file:
    json.dump(data, file, indent=4)

# Reading JSON
with open("data.json", "r") as file:
    loaded = json.load(file)
    print(loaded["students"][0]["name"])  # Alice
```

---

## Exception Handling with Files

```python
# Handle file not found
try:
    with open("nonexistent.txt", "r") as file:
        content = file.read()
except FileNotFoundError:
    print("File not found!")
except PermissionError:
    print("No permission to read this file!")
except Exception as e:
    print(f"An error occurred: {e}")
```

---

## Summary

| Operation          | Code                                   | Description                    |
|--------------------|----------------------------------------|--------------------------------|
| Open file          | `open("file.txt", "r")`              | Open for reading               |
| With statement     | `with open(...) as f:`                | Auto-close (recommended)       |
| Read all           | `f.read()`                             | Entire file as string          |
| Read line          | `f.readline()`                         | One line                       |
| Read all lines     | `f.readlines()`                        | List of lines                  |
| Loop lines         | `for line in f:`                       | Efficient line-by-line         |
| Write              | `f.write("text")`                      | Write text                     |
| Write mode         | `open("f.txt", "w")`                  | Overwrite                      |
| Append mode        | `open("f.txt", "a")`                  | Add to end                     |
| Check exists       | `os.path.exists("f.txt")`             | File exists?                   |
| CSV                | `csv.reader()` / `csv.writer()`       | Read/write CSV files           |
| JSON               | `json.load()` / `json.dump()`         | Read/write JSON files          |

---

**Previous:** [← 13 - Modules and Packages](13_Modules_and_Packages.md)
**Next:** [15 - Exception Handling →](15_Exception_Handling.md)
