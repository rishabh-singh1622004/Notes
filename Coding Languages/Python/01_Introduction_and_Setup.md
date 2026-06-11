# 01 - Introduction to Python & Setup

## What is Python?

Python is a **high-level, interpreted, general-purpose** programming language created by **Guido van Rossum** in **1991**. It is known for its simple and readable syntax, making it one of the best languages for beginners.

### Why Learn Python?

- **Easy to Read & Write** — Python code looks like plain English
- **Versatile** — Used in web development, data science, AI/ML, automation, game development, and more
- **Huge Community** — Tons of libraries, tutorials, and support
- **Cross-Platform** — Runs on Windows, macOS, Linux
- **In-Demand** — One of the most popular languages in the job market

### Where is Python Used?

```mermaid
mindmap
  root((Python))
    Web Development
      Django
      Flask
      FastAPI
    Data Science
      Pandas
      NumPy
      Matplotlib
    Machine Learning
      TensorFlow
      PyTorch
      Scikit-learn
    Automation
      Scripting
      Web Scraping
      Testing
    Game Development
      Pygame
    Desktop Apps
      Tkinter
      PyQt
```

---

## Python vs Other Languages

| Feature        | Python          | C/C++           | Java            |
|----------------|-----------------|-----------------|-----------------|
| Syntax         | Simple          | Complex         | Moderate        |
| Typing         | Dynamic         | Static          | Static          |
| Speed          | Slower          | Fastest         | Fast            |
| Learning Curve | Easy            | Hard            | Moderate        |
| Use Case       | General Purpose | System/Embedded | Enterprise      |

---

## How Python Works

```mermaid
flowchart LR
    A["You write Python code\n(.py file)"] --> B["Python Interpreter\nreads your code"]
    B --> C["Converts to Bytecode\n(.pyc file)"]
    C --> D["Python Virtual Machine\n(PVM) executes it"]
    D --> E["Output on Screen"]
```

> **Key Point:** Python is an **interpreted** language — it executes code line by line, unlike C/C++ which compiles the entire program first.

---

## Installing Python

### Step 1: Download Python

1. Go to [https://www.python.org/downloads/](https://www.python.org/downloads/)
2. Click **"Download Python 3.x.x"** (latest version)

### Step 2: Install Python (Windows)

1. Run the installer
2. **⚠️ IMPORTANT:** Check the box **"Add Python to PATH"**
3. Click **"Install Now"**

### Step 3: Verify Installation

Open your terminal (Command Prompt / PowerShell) and type:

```bash
python --version
```

Output:
```
Python 3.12.0
```

Also check pip (Python's package manager):
```bash
pip --version
```

---

## Setting Up Your Editor

You can write Python code in any text editor, but these are the best options:

| Editor         | Best For             |
|----------------|----------------------|
| **VS Code**    | All-purpose coding   |
| **PyCharm**    | Python-specific IDE  |
| **Jupyter**    | Data Science         |
| **IDLE**       | Quick practice       |

### Recommended: VS Code Setup

1. Install [VS Code](https://code.visualstudio.com/)
2. Install the **Python extension** by Microsoft
3. Select your Python interpreter: `Ctrl + Shift + P` → "Python: Select Interpreter"

---

## Your First Python Program

Create a file called `hello.py` and write:

```python
print("Hello, World!")
```

### Run it:

```bash
python hello.py
```

### Output:

```
Hello, World!
```

> `print()` is a built-in function that displays text on the screen.

---

## Python Interactive Mode (REPL)

You can also run Python directly in the terminal:

```bash
python
```

This opens the **interactive shell** (REPL — Read, Eval, Print, Loop):

```python
>>> 2 + 3
5
>>> print("Hi!")
Hi!
>>> exit()
```

> Great for quick experiments and testing small code snippets.

---

## Comments in Python

Comments are notes in your code that Python ignores. They help explain your code.

### Single-line Comment

```python
# This is a single-line comment
print("Hello")  # This prints Hello
```

### Multi-line Comment

```python
"""
This is a multi-line comment.
Also called a docstring when used
inside functions or classes.
"""
print("World")
```

---

## Python Indentation

Python uses **indentation** (spaces/tabs) to define blocks of code instead of curly braces `{}`.

```python
# ✅ Correct
if True:
    print("This is indented correctly")

# ❌ Wrong — will cause an error
if True:
print("This will cause an IndentationError")
```

> **Rule:** Use **4 spaces** for each level of indentation (this is the standard).

---

## Summary

| Concept                | Key Point                                      |
|------------------------|-------------------------------------------------|
| Python                 | High-level, interpreted, easy-to-learn language |
| Created by             | Guido van Rossum (1991)                         |
| File Extension         | `.py`                                           |
| Run a program          | `python filename.py`                            |
| Interactive Mode       | Type `python` in terminal                       |
| Comments               | `#` for single-line, `"""..."""` for multi-line |
| Indentation            | 4 spaces per block (mandatory)                  |

---

**Next:** [02 - Variables and Data Types →](02_Variables_and_Data_Types.md)
