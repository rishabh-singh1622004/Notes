# 04 - Strings

## What is a String?

A **string** is a sequence of characters enclosed in quotes. Strings are one of the most commonly used data types in Python.

```python
name = "Alice"
greeting = 'Hello, World!'
paragraph = """This is a
multi-line string."""

print(type(name))  # <class 'str'>
```

> Strings are **immutable** — once created, you cannot change individual characters.

---

## Creating Strings

```python
# Single quotes
s1 = 'Hello'

# Double quotes
s2 = "Hello"

# Triple quotes (multi-line)
s3 = '''This is
a multi-line
string'''

s4 = """Another
multi-line string"""

# Empty string
s5 = ""
```

### Quotes Inside Strings

```python
# Use different quotes to include the other
msg1 = "It's a beautiful day"
msg2 = 'He said "Hello"'

# Or use escape character
msg3 = 'It\'s a beautiful day'
msg4 = "He said \"Hello\""
```

---

## Escape Characters

Special characters that start with `\`.

| Escape | Meaning           | Example              | Output        |
|--------|-------------------|----------------------|---------------|
| `\n`   | New line          | `"Hi\nBye"`          | Hi<br>Bye     |
| `\t`   | Tab               | `"Hi\tBye"`          | Hi    Bye     |
| `\\`   | Backslash         | `"C:\\Users"`         | C:\Users      |
| `\'`   | Single quote      | `'It\'s'`            | It's          |
| `\"`   | Double quote      | `"He said \"Hi\""`   | He said "Hi"  |

```python
print("Hello\nWorld")    # prints on two lines
print("Name\tAge")       # tab spacing
print("C:\\Users\\file") # prints: C:\Users\file
```

### Raw Strings

Prefix with `r` to ignore escape characters:

```python
path = r"C:\Users\new_folder\test"
print(path)  # C:\Users\new_folder\test (no escaping needed)
```

---

## String Indexing

Each character has a position (index) starting from **0**.

```
 S  t  r  i  n  g
 0  1  2  3  4  5    ← positive index
-6 -5 -4 -3 -2 -1   ← negative index
```

```python
text = "Python"

print(text[0])    # P  (first character)
print(text[1])    # y
print(text[-1])   # n  (last character)
print(text[-2])   # o  (second to last)
```

---

## String Slicing

Extract a portion of a string using `[start:end:step]`.

```mermaid
flowchart LR
    A["text = 'Python'"] --> B["text[0:3] → 'Pyt'"]
    A --> C["text[2:5] → 'tho'"]
    A --> D["text[:4] → 'Pyth'"]
    A --> E["text[2:] → 'thon'"]
    A --> F["text[::2] → 'Pto'"]
    A --> G["text[::-1] → 'nohtyP'"]
```

```python
text = "Python"

print(text[0:3])    # Pyt   (index 0, 1, 2 — end is excluded)
print(text[2:5])    # tho
print(text[:4])     # Pyth  (from start to index 3)
print(text[2:])     # thon  (from index 2 to end)
print(text[:])      # Python (full copy)

# With step
print(text[::2])    # Pto   (every 2nd character)
print(text[1::2])   # yhn   (starting from index 1, every 2nd)

# Reverse a string
print(text[::-1])   # nohtyP
```

---

## String Methods

Python has many built-in string methods. Here are the most useful ones:

### Case Methods

```python
text = "Hello, World!"

print(text.upper())       # HELLO, WORLD!
print(text.lower())       # hello, world!
print(text.title())       # Hello, World!
print(text.capitalize())  # Hello, world!
print(text.swapcase())    # hELLO, wORLD!
```

### Search Methods

```python
text = "Hello, World!"

print(text.find("World"))      # 7  (index where "World" starts)
print(text.find("Python"))     # -1 (not found)
print(text.index("World"))     # 7  (same as find, but raises error if not found)
print(text.count("l"))         # 3  (number of occurrences)
print(text.startswith("Hello"))# True
print(text.endswith("!"))      # True
```

### Modify Methods

```python
text = "  Hello, World!  "

print(text.strip())       # "Hello, World!"   (removes spaces from both sides)
print(text.lstrip())      # "Hello, World!  " (removes left spaces)
print(text.rstrip())      # "  Hello, World!" (removes right spaces)

text2 = "Hello, World!"
print(text2.replace("World", "Python"))  # Hello, Python!
print(text2.replace("l", "L", 2))        # HeLLo, World! (replace first 2)
```

### Check Methods

```python
print("hello".isalpha())     # True  (only letters)
print("12345".isdigit())     # True  (only digits)
print("hello123".isalnum())  # True  (letters and digits)
print("   ".isspace())       # True  (only whitespace)
print("Hello".isupper())     # False
print("hello".islower())     # True
print("Hello World".istitle())  # True (title case)
```

### Split and Join

```python
# Split a string into a list
text = "apple,banana,cherry"
fruits = text.split(",")
print(fruits)  # ['apple', 'banana', 'cherry']

sentence = "Hello World Python"
words = sentence.split()  # splits by space (default)
print(words)   # ['Hello', 'World', 'Python']

# Join a list into a string
fruits = ['apple', 'banana', 'cherry']
result = ", ".join(fruits)
print(result)  # apple, banana, cherry

result2 = " → ".join(fruits)
print(result2)  # apple → banana → cherry
```

---

## String Formatting

### Method 1: f-strings (Recommended — Python 3.6+)

```python
name = "Alice"
age = 25

print(f"My name is {name} and I am {age} years old.")
# My name is Alice and I am 25 years old.

# Expressions inside f-strings
print(f"Next year I'll be {age + 1}")  # Next year I'll be 26
print(f"Name in caps: {name.upper()}")  # Name in caps: ALICE

# Formatting numbers
pi = 3.14159
print(f"Pi is approximately {pi:.2f}")  # Pi is approximately 3.14

price = 49.99
print(f"Price: ${price:>10.2f}")   # right-aligned, 10 chars wide
print(f"Count: {42:05d}")          # Count: 00042 (zero-padded)
```

### Method 2: `.format()` Method

```python
name = "Alice"
age = 25

print("My name is {} and I am {} years old.".format(name, age))
print("My name is {0} and I am {1} years old.".format(name, age))
print("My name is {n} and I am {a} years old.".format(n=name, a=age))
```

### Method 3: `%` Operator (Old Style)

```python
name = "Alice"
age = 25

print("My name is %s and I am %d years old." % (name, age))
# %s = string, %d = integer, %f = float
```

> **Always prefer f-strings** — they are the most readable and modern way.

---

## String Concatenation & Repetition

```python
# Concatenation (joining strings with +)
first = "Hello"
second = "World"
result = first + " " + second
print(result)  # Hello World

# Repetition (repeating strings with *)
line = "-" * 30
print(line)  # ------------------------------

laugh = "Ha" * 3
print(laugh)  # HaHaHa
```

> **Warning:** You cannot concatenate a string with a number directly.

```python
age = 25
# print("Age: " + age)  ❌ TypeError!
print("Age: " + str(age))  # ✅ Convert to string first
print(f"Age: {age}")        # ✅ Or use f-string
```

---

## String Length

```python
text = "Hello, World!"
print(len(text))  # 13 (includes spaces and punctuation)

empty = ""
print(len(empty))  # 0
```

---

## Iterating Over Strings

```python
word = "Python"

# Using for loop
for char in word:
    print(char, end=" ")  # P y t h o n

# Using index
for i in range(len(word)):
    print(f"Index {i}: {word[i]}")
```

---

## Checking Substrings

```python
text = "Python is awesome"

# Using 'in'
print("Python" in text)      # True
print("Java" in text)        # False
print("Java" not in text)    # True
```

---

## Common String Operations

```python
# Check if string is empty
s = ""
if not s:
    print("String is empty")  # ✅ Pythonic way

# Reverse a string
text = "Hello"
reversed_text = text[::-1]
print(reversed_text)  # olleH

# Check palindrome
word = "madam"
print(word == word[::-1])  # True

# Remove specific characters
text = "Hello, World!"
clean = text.replace(",", "").replace("!", "")
print(clean)  # Hello World

# Center, left-justify, right-justify
print("Hello".center(20, "-"))   # -------Hello--------
print("Hello".ljust(20, "-"))    # Hello---------------
print("Hello".rjust(20, "-"))    # ---------------Hello
```

---

## Summary

| Operation           | Example                          | Description                     |
|---------------------|----------------------------------|---------------------------------|
| Create              | `s = "Hello"`                    | Single/double/triple quotes     |
| Index               | `s[0]`, `s[-1]`                  | Access individual character     |
| Slice               | `s[1:4]`, `s[::-1]`             | Extract substring               |
| Length              | `len(s)`                         | Number of characters            |
| Concatenate         | `s1 + s2`                        | Join strings                    |
| Repeat              | `s * 3`                          | Repeat string                   |
| f-string            | `f"Hi {name}"`                   | String formatting               |
| `split()`           | `s.split(",")`                   | String → List                   |
| `join()`            | `", ".join(list)`                | List → String                   |
| `upper()`/`lower()` | `s.upper()`                     | Change case                     |
| `strip()`           | `s.strip()`                      | Remove whitespace               |
| `replace()`         | `s.replace("a", "b")`           | Replace substring               |
| `find()`            | `s.find("sub")`                  | Find position of substring      |
| `in`                | `"sub" in s`                     | Check if substring exists       |

---

**Previous:** [← 03 - Operators](03_Operators.md)
**Next:** [05 - Input and Output →](05_Input_and_Output.md)
