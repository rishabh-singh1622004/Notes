# 02 - Variables and Data Types

## What is a Variable?

A **variable** is a name that stores a value in memory. Think of it as a **labeled box** where you keep data.

```python
name = "Alice"      # storing text
age = 25            # storing a number
height = 5.6        # storing a decimal number
is_student = True   # storing True/False
```

```mermaid
flowchart LR
    subgraph Memory
        A["name → 'Alice'"]
        B["age → 25"]
        C["height → 5.6"]
        D["is_student → True"]
    end
```

> In Python, you **don't need to declare** the type of a variable. Python figures it out automatically — this is called **dynamic typing**.

---

## Rules for Naming Variables

| Rule                                  | Example ✅      | Example ❌        |
|---------------------------------------|-----------------|-------------------|
| Must start with a letter or `_`       | `name`, `_age`  | `1name`           |
| Can contain letters, digits, `_`      | `my_var2`       | `my-var`          |
| Cannot use Python keywords            | `score`         | `class`, `if`     |
| Case-sensitive                        | `Name ≠ name`   |                   |
| No spaces allowed                     | `my_name`       | `my name`         |

### Naming Conventions

```python
# ✅ Good variable names (snake_case)
first_name = "John"
total_marks = 95
is_active = True

# ❌ Bad variable names
x = "John"         # not descriptive
FirstName = "John"  # use snake_case in Python, not CamelCase
```

---

## Data Types in Python

Python has several built-in data types:

```mermaid
graph TD
    A[Python Data Types] --> B[Numeric]
    A --> C[Text]
    A --> D[Boolean]
    A --> E[Sequence]
    A --> F[Mapping]
    A --> G[Set]
    A --> H[None]

    B --> B1["int → 10, -5"]
    B --> B2["float → 3.14, -0.5"]
    B --> B3["complex → 3+4j"]

    C --> C1["str → 'Hello'"]

    D --> D1["bool → True, False"]

    E --> E1["list → [1, 2, 3]"]
    E --> E2["tuple → (1, 2, 3)"]
    E --> E3["range → range(5)"]

    F --> F1["dict → {'a': 1}"]

    G --> G1["set → {1, 2, 3}"]
    G --> G2["frozenset"]

    H --> H1["NoneType → None"]
```

---

## Numeric Types

### 1. Integer (`int`)

Whole numbers, positive or negative, without decimals.

```python
age = 25
temperature = -10
big_number = 1_000_000  # underscores for readability

print(type(age))  # <class 'int'>
```

### 2. Float (`float`)

Numbers with decimal points.

```python
price = 19.99
pi = 3.14159
negative = -0.5

print(type(price))  # <class 'float'>
```

### 3. Complex (`complex`)

Numbers with a real and imaginary part (used in math/science).

```python
z = 3 + 4j
print(z.real)  # 3.0
print(z.imag)  # 4.0
print(type(z)) # <class 'complex'>
```

---

## Text Type

### String (`str`)

A sequence of characters enclosed in quotes.

```python
name = "Alice"
greeting = 'Hello, World!'
paragraph = """This is a
multi-line string."""

print(type(name))  # <class 'str'>
```

> You can use single quotes `'...'`, double quotes `"..."`, or triple quotes `"""..."""` for strings.

---

## Boolean Type (`bool`)

Represents **True** or **False**. Used for conditions and logic.

```python
is_sunny = True
is_raining = False

print(type(is_sunny))  # <class 'bool'>

# Booleans are actually numbers
print(True + True)   # 2
print(True + False)  # 1
print(False + False) # 0
```

---

## None Type

`None` represents the **absence of a value** (like `null` in other languages).

```python
result = None
print(result)        # None
print(type(result))  # <class 'NoneType'>
```

---

## Checking Data Types

Use the `type()` function to check the data type of any variable.

```python
x = 10
y = 3.14
z = "Hello"
w = True

print(type(x))  # <class 'int'>
print(type(y))  # <class 'float'>
print(type(z))  # <class 'str'>
print(type(w))  # <class 'bool'>
```

Use `isinstance()` to check if a variable is of a specific type:

```python
age = 25
print(isinstance(age, int))    # True
print(isinstance(age, float))  # False
```

---

## Type Conversion (Casting)

You can convert one data type to another.

```mermaid
flowchart LR
    A["int(3.7) → 3"] 
    B["float(5) → 5.0"]
    C["str(100) → '100'"]
    D["int('25') → 25"]
    E["bool(0) → False"]
    F["bool(1) → True"]
```

### Examples

```python
# String to Integer
num_str = "42"
num = int(num_str)
print(num, type(num))  # 42 <class 'int'>

# Integer to Float
x = float(10)
print(x)  # 10.0

# Float to Integer (removes decimal, does NOT round)
y = int(3.9)
print(y)  # 3

# Number to String
age = 25
age_str = str(age)
print("I am " + age_str + " years old")  # I am 25 years old

# To Boolean
print(bool(0))      # False
print(bool(1))      # True
print(bool(""))     # False (empty string)
print(bool("Hi"))   # True  (non-empty string)
print(bool(None))   # False
```

### What is Falsy and Truthy?

| Falsy Values ❌          | Truthy Values ✅          |
|--------------------------|---------------------------|
| `False`                  | `True`                    |
| `0`, `0.0`              | Any non-zero number       |
| `""` (empty string)     | Any non-empty string      |
| `[]` (empty list)       | Non-empty list            |
| `{}` (empty dict)       | Non-empty dict            |
| `None`                  | Everything else           |

---

## Multiple Assignment

Python lets you assign values to multiple variables in one line.

```python
# Assign different values
a, b, c = 1, 2, 3
print(a, b, c)  # 1 2 3

# Assign same value
x = y = z = 0
print(x, y, z)  # 0 0 0

# Swap two variables (no temp needed!)
a, b = 10, 20
a, b = b, a
print(a, b)  # 20 10
```

---

## Constants

Python doesn't have built-in constants, but by convention, we use **ALL_UPPERCASE** names for values that shouldn't change.

```python
PI = 3.14159
MAX_SPEED = 300
GRAVITY = 9.8

# Python won't stop you from changing it, but you shouldn't!
```

---

## The `id()` Function

Every object in Python has a unique identity (memory address). Use `id()` to see it.

```python
x = 10
y = 10
print(id(x))  # e.g., 140234567890
print(id(y))  # same as x! (Python reuses memory for small integers)

z = 10000
w = 10000
print(id(z) == id(w))  # may be True or False
```

---

## Summary

| Concept         | Example                      | Description                      |
|-----------------|------------------------------|----------------------------------|
| Variable        | `x = 10`                     | Named storage for data           |
| `int`           | `42`, `-5`                   | Whole numbers                    |
| `float`         | `3.14`, `-0.5`               | Decimal numbers                  |
| `str`           | `"Hello"`                    | Text / characters                |
| `bool`          | `True`, `False`              | Logical values                   |
| `None`          | `None`                       | Absence of value                 |
| `type()`        | `type(x)`                    | Check data type                  |
| `isinstance()`  | `isinstance(x, int)`        | Check if specific type           |
| Type Conversion | `int("5")`, `str(10)`        | Convert between types            |

---

**Previous:** [← 01 - Introduction and Setup](01_Introduction_and_Setup.md)
**Next:** [03 - Operators →](03_Operators.md)
