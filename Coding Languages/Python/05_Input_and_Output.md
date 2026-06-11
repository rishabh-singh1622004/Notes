# 05 - Input and Output

## The `print()` Function

`print()` displays output on the screen.

### Basic Usage

```python
print("Hello, World!")          # Hello, World!
print(42)                       # 42
print(3.14)                     # 3.14
print(True)                     # True
```

### Printing Multiple Values

```python
name = "Alice"
age = 25

print("Name:", name, "Age:", age)  # Name: Alice Age: 25
# By default, values are separated by a space
```

### The `sep` Parameter

Changes the separator between values (default is a space).

```python
print("A", "B", "C")                # A B C
print("A", "B", "C", sep=", ")      # A, B, C
print("A", "B", "C", sep=" → ")     # A → B → C
print("A", "B", "C", sep="")        # ABC
print(2025, 6, 11, sep="-")         # 2025-6-11
```

### The `end` Parameter

Changes what is printed at the end (default is `\n` — new line).

```python
print("Hello", end=" ")
print("World")
# Output: Hello World (on same line)

# Printing on the same line in a loop
for i in range(5):
    print(i, end=" ")
# Output: 0 1 2 3 4
```

### Printing Special Characters

```python
print("Line 1\nLine 2")       # new line
print("Col1\tCol2\tCol3")     # tab spacing
print("She said \"Hi\"")      # escaped quotes
print("Path: C:\\Users")      # backslash
```

---

## The `input()` Function

`input()` reads user input from the keyboard. **It always returns a string.**

```mermaid
flowchart LR
    A["input('Enter name: ')"] --> B["User types: Alice"]
    B --> C["Returns: 'Alice'\n(always a string)"]
```

### Basic Input

```python
name = input("Enter your name: ")
print(f"Hello, {name}!")
```

```
Enter your name: Alice
Hello, Alice!
```

### Input is Always a String!

```python
age = input("Enter your age: ")
print(type(age))  # <class 'str'> — NOT int!

# You must convert it manually
age = int(input("Enter your age: "))
print(type(age))  # <class 'int'>
print(f"Next year you'll be {age + 1}")
```

### Getting Different Types of Input

```python
# Integer input
age = int(input("Enter age: "))

# Float input
price = float(input("Enter price: "))

# Boolean-like input
answer = input("Continue? (yes/no): ")
is_yes = answer.lower() == "yes"
```

### Multiple Inputs on One Line

```python
# Using split()
x, y = input("Enter two numbers (space-separated): ").split()
x = int(x)
y = int(y)
print(f"Sum = {x + y}")

# Shorter way using map()
a, b = map(int, input("Enter two numbers: ").split())
print(f"Sum = {a + b}")
```

---

## Formatted Output

### f-strings (Best Method)

```python
name = "Alice"
age = 25
gpa = 3.8567

print(f"Name: {name}")
print(f"Age: {age}")
print(f"GPA: {gpa:.2f}")          # 3.86 (2 decimal places)
print(f"{'Hello':>20}")           # right-align in 20 chars
print(f"{'Hello':<20}")           # left-align in 20 chars
print(f"{'Hello':^20}")           # center in 20 chars
print(f"{'Hello':*^20}")          # center with * fill
print(f"{1000000:,}")             # 1,000,000 (comma separator)
print(f"{0.85:.0%}")              # 85% (percentage format)
```

### Number Formatting Cheat Sheet

| Format   | Example              | Output       | Description              |
|----------|----------------------|--------------|--------------------------|
| `:.2f`   | `f"{3.14159:.2f}"`   | `3.14`       | 2 decimal places         |
| `:05d`   | `f"{42:05d}"`        | `00042`      | Zero-padded, 5 digits    |
| `:,`     | `f"{1000000:,}"`     | `1,000,000`  | Comma separator          |
| `:.0%`   | `f"{0.85:.0%}"`      | `85%`        | Percentage               |
| `:>10`   | `f"{'Hi':>10}"`      | `        Hi` | Right-align              |
| `:<10`   | `f"{'Hi':<10}"`      | `Hi        ` | Left-align               |
| `:^10`   | `f"{'Hi':^10}"`      | `    Hi    ` | Center-align             |
| `:b`     | `f"{10:b}"`          | `1010`       | Binary                   |
| `:o`     | `f"{10:o}"`          | `12`         | Octal                    |
| `:x`     | `f"{255:x}"`         | `ff`         | Hexadecimal              |
| `:e`     | `f"{1500:e}"`        | `1.5e+03`    | Scientific notation      |

---

## Practical Examples

### Example 1: Simple Calculator

```python
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

print(f"Sum: {num1 + num2}")
print(f"Difference: {num1 - num2}")
print(f"Product: {num1 * num2}")
print(f"Quotient: {num1 / num2:.2f}")
```

### Example 2: Formatted Receipt

```python
item = input("Item name: ")
price = float(input("Price: "))
qty = int(input("Quantity: "))

total = price * qty
print("\n--- RECEIPT ---")
print(f"{'Item':<15} {'Price':>10} {'Qty':>5} {'Total':>10}")
print("-" * 42)
print(f"{item:<15} {price:>10.2f} {qty:>5} {total:>10.2f}")
```

### Example 3: Temperature Converter

```python
celsius = float(input("Enter temperature in Celsius: "))
fahrenheit = (celsius * 9/5) + 32
print(f"{celsius}°C = {fahrenheit:.1f}°F")
```

---

## Summary

| Function/Feature   | Example                              | Description                 |
|--------------------|--------------------------------------|-----------------------------|
| `print()`          | `print("Hello")`                     | Display output              |
| `sep`              | `print("A", "B", sep="-")`          | Change separator            |
| `end`              | `print("Hi", end=" ")`              | Change line ending          |
| `input()`          | `name = input("Name: ")`            | Read user input (as string) |
| `int(input())`     | `age = int(input("Age: "))`         | Read integer input          |
| `float(input())`   | `price = float(input("Price: "))`   | Read float input            |
| `split()`          | `a, b = input().split()`            | Read multiple inputs        |
| `map()`            | `a, b = map(int, input().split())`  | Convert multiple inputs     |
| f-string format    | `f"{value:.2f}"`                     | Formatted output            |

---

**Previous:** [← 04 - Strings](04_Strings.md)
**Next:** [06 - Control Flow →](06_Control_Flow.md)
