# 13 - Modules and Packages

## What is a Module?

A **module** is simply a Python file (`.py`) that contains code (functions, variables, classes) you can reuse in other files.

```mermaid
flowchart LR
    A["my_module.py\n(contains functions)"] -->|"import"| B["main.py\n(uses those functions)"]
```

### Why Use Modules?

- **Organize** code into separate files
- **Reuse** code across multiple programs
- **Avoid** repeating the same code

---

## Importing Modules

### Built-in Modules

Python comes with many built-in modules ready to use.

```python
# Import entire module
import math

print(math.pi)          # 3.141592653589793
print(math.sqrt(16))    # 4.0
print(math.ceil(3.2))   # 4
print(math.floor(3.8))  # 3
```

### Import Specific Items

```python
# Import specific functions/variables
from math import pi, sqrt

print(pi)         # 3.141592653589793
print(sqrt(25))   # 5.0
# No need to write math.pi or math.sqrt
```

### Import with Alias

```python
# Give a shorter name
import math as m

print(m.pi)       # 3.141592653589793
print(m.sqrt(9))  # 3.0
```

### Import Everything (Not Recommended)

```python
from math import *   # imports everything

print(pi)
print(sqrt(16))
# ⚠️ Avoid this — can cause naming conflicts
```

---

## Common Built-in Modules

### `math` — Mathematical Functions

```python
import math

print(math.pi)           # 3.141592653589793
print(math.e)            # 2.718281828459045
print(math.sqrt(144))    # 12.0
print(math.pow(2, 10))   # 1024.0
print(math.ceil(3.1))    # 4
print(math.floor(3.9))   # 3
print(math.factorial(5)) # 120
print(math.log(100, 10)) # 2.0
print(math.gcd(12, 18))  # 6
```

### `random` — Random Numbers

```python
import random

print(random.random())           # random float between 0 and 1
print(random.randint(1, 100))    # random integer between 1 and 100
print(random.uniform(1.0, 10.0)) # random float between 1.0 and 10.0
print(random.choice(["a", "b", "c"]))  # random item from list

# Shuffle a list
cards = [1, 2, 3, 4, 5]
random.shuffle(cards)
print(cards)  # e.g., [3, 1, 5, 2, 4]

# Random sample (pick N items without replacement)
print(random.sample(range(1, 50), 6))  # e.g., [7, 23, 42, 3, 18, 31]
```

### `os` — Operating System Interface

```python
import os

print(os.getcwd())         # current working directory
print(os.listdir("."))     # list files in current directory
print(os.path.exists("test.txt"))  # check if file exists
print(os.path.join("folder", "file.txt"))  # join paths safely

# os.mkdir("new_folder")   # create a directory
# os.remove("file.txt")    # delete a file
# os.rename("old.txt", "new.txt")  # rename a file
```

### `datetime` — Date and Time

```python
from datetime import datetime, date, timedelta

now = datetime.now()
print(now)                          # 2026-06-11 14:30:00.123456
print(now.strftime("%d/%m/%Y"))     # 11/06/2026
print(now.strftime("%I:%M %p"))     # 02:30 PM

today = date.today()
print(today)  # 2026-06-11

# Date arithmetic
tomorrow = today + timedelta(days=1)
print(tomorrow)  # 2026-06-12
```

### `json` — Work with JSON Data

```python
import json

# Python dict → JSON string
data = {"name": "Alice", "age": 25}
json_str = json.dumps(data)
print(json_str)  # {"name": "Alice", "age": 25}

# JSON string → Python dict
json_str = '{"name": "Bob", "age": 30}'
data = json.loads(json_str)
print(data["name"])  # Bob
```

---

## Creating Your Own Module

### Step 1: Create a Module File

Create `my_utils.py`:

```python
# my_utils.py

def greet(name):
    return f"Hello, {name}!"

def add(a, b):
    return a + b

PI = 3.14159
```

### Step 2: Import and Use It

Create `main.py` in the same folder:

```python
# main.py
import my_utils

print(my_utils.greet("Alice"))   # Hello, Alice!
print(my_utils.add(3, 5))       # 8
print(my_utils.PI)               # 3.14159

# Or import specific items
from my_utils import greet, PI
print(greet("Bob"))  # Hello, Bob!
```

```mermaid
flowchart LR
    subgraph "my_utils.py"
        A["greet()"]
        B["add()"]
        C["PI = 3.14159"]
    end
    subgraph "main.py"
        D["import my_utils"]
        E["my_utils.greet()"]
        F["my_utils.add()"]
    end
    A --> E
    B --> F
```

---

## The `__name__` Variable

Every Python file has a special variable `__name__`:
- If the file is **run directly**: `__name__` = `"__main__"`
- If the file is **imported**: `__name__` = the module's name

```python
# my_module.py

def greet(name):
    return f"Hello, {name}!"

# This code runs ONLY when the file is executed directly
if __name__ == "__main__":
    print(greet("Test"))
    print("This file was run directly")
```

```python
# main.py
import my_module

print(my_module.greet("Alice"))
# "This file was run directly" does NOT print here
```

> This is a very common pattern — use it to include test code that doesn't run on import.

---

## Packages

A **package** is a folder containing multiple modules, with a special `__init__.py` file.

```
my_package/
├── __init__.py      ← makes it a package (can be empty)
├── math_utils.py
├── string_utils.py
└── file_utils.py
```

### Using a Package

```python
# Import from package
from my_package import math_utils
from my_package.string_utils import capitalize_words

# Or
import my_package.math_utils as mu
```

---

## Installing External Packages with `pip`

**pip** is Python's package manager for installing third-party packages from PyPI.

### Basic pip Commands

```bash
# Install a package
pip install requests

# Install specific version
pip install requests==2.28.0

# Upgrade a package
pip install --upgrade requests

# Uninstall a package
pip uninstall requests

# List installed packages
pip list

# Show package info
pip show requests

# Save all installed packages to a file
pip freeze > requirements.txt

# Install from requirements file
pip install -r requirements.txt
```

### Popular Third-Party Packages

| Package      | Purpose                  |
|--------------|--------------------------|
| `requests`   | HTTP requests            |
| `flask`      | Web framework            |
| `django`     | Web framework            |
| `numpy`      | Numerical computing      |
| `pandas`     | Data analysis            |
| `matplotlib` | Data visualization       |
| `pillow`     | Image processing         |
| `beautifulsoup4` | Web scraping        |
| `pytest`     | Testing                  |

---

## Exploring a Module

```python
import math

# See all available functions/variables
print(dir(math))

# Get help on a specific function
help(math.sqrt)
```

---

## Summary

| Concept               | Example                              | Description                     |
|-----------------------|--------------------------------------|---------------------------------|
| Import module         | `import math`                        | Use entire module               |
| Import specific       | `from math import sqrt`             | Import specific items           |
| Alias                 | `import math as m`                  | Shorter name                    |
| Create module         | Create a `.py` file                 | Your own reusable code          |
| `__name__`            | `if __name__ == "__main__":`        | Run code only when executed     |
| Package               | Folder with `__init__.py`           | Collection of modules           |
| pip install           | `pip install package_name`          | Install external packages       |
| pip freeze            | `pip freeze > requirements.txt`     | Save dependencies               |
| `dir(module)`         | `dir(math)`                          | List module contents            |

---

**Previous:** [← 12 - Functions](12_Functions.md)
**Next:** [14 - File Handling →](14_File_Handling.md)
