# 06 - Control Flow (Conditional Statements)

## What is Control Flow?

Control flow lets your program **make decisions** and execute different code based on conditions.

```mermaid
flowchart TD
    A[Start] --> B{Is it raining?}
    B -->|Yes| C[Take umbrella]
    B -->|No| D[Enjoy the sun]
    C --> E[Go outside]
    D --> E
    E[End]
```

---

## The `if` Statement

Executes a block of code only **if** a condition is `True`.

```python
age = 18

if age >= 18:
    print("You are an adult")
    print("You can vote")
```

```
You are an adult
You can vote
```

> **Remember:** The code inside `if` must be **indented** (4 spaces).

---

## The `if-else` Statement

Executes one block if the condition is `True`, another if it is `False`.

```python
age = 15

if age >= 18:
    print("You are an adult")
else:
    print("You are a minor")
```

```
You are a minor
```

```mermaid
flowchart TD
    A["age = 15"] --> B{"age >= 18?"}
    B -->|True| C["You are an adult"]
    B -->|False| D["You are a minor"]
```

---

## The `if-elif-else` Statement

Check **multiple conditions** in sequence.

```python
marks = 75

if marks >= 90:
    grade = "A+"
elif marks >= 80:
    grade = "A"
elif marks >= 70:
    grade = "B"
elif marks >= 60:
    grade = "C"
elif marks >= 50:
    grade = "D"
else:
    grade = "F"

print(f"Your grade: {grade}")  # Your grade: B
```

```mermaid
flowchart TD
    A["marks = 75"] --> B{"marks >= 90?"}
    B -->|Yes| C["A+"]
    B -->|No| D{"marks >= 80?"}
    D -->|Yes| E["A"]
    D -->|No| F{"marks >= 70?"}
    F -->|Yes| G["B ✓"]
    F -->|No| H{"marks >= 60?"}
    H -->|Yes| I["C"]
    H -->|No| J{"marks >= 50?"}
    J -->|Yes| K["D"]
    J -->|No| L["F"]
```

> `elif` is short for "else if". You can have as many `elif` blocks as needed.

---

## Nested `if` Statements

An `if` inside another `if`.

```python
age = 25
has_license = True

if age >= 18:
    if has_license:
        print("You can drive")
    else:
        print("You need a license first")
else:
    print("You are too young to drive")
```

> **Tip:** Avoid deep nesting — use `and`/`or` to combine conditions instead.

```python
# Better approach — same logic, less nesting
if age >= 18 and has_license:
    print("You can drive")
elif age >= 18:
    print("You need a license first")
else:
    print("You are too young to drive")
```

---

## Conditional Expressions (Ternary Operator)

Write simple `if-else` in a single line.

```python
# Syntax: value_if_true if condition else value_if_false

age = 20
status = "Adult" if age >= 18 else "Minor"
print(status)  # Adult

# Another example
x = 10
result = "Even" if x % 2 == 0 else "Odd"
print(result)  # Even
```

---

## The `match-case` Statement (Python 3.10+)

Similar to `switch-case` in other languages. Great for matching specific values.

```python
command = input("Enter command: ")

match command:
    case "start":
        print("Starting the program...")
    case "stop":
        print("Stopping the program...")
    case "pause":
        print("Pausing the program...")
    case _:
        print("Unknown command")
```

> `_` is the **wildcard** pattern — it matches anything (like `default` in other languages).

### Matching with Patterns

```python
# Matching multiple values
status_code = 404

match status_code:
    case 200:
        print("OK")
    case 301 | 302:
        print("Redirect")  # matches 301 OR 302
    case 404:
        print("Not Found")
    case 500:
        print("Server Error")
    case _:
        print("Unknown status code")
```

### Matching with Variables

```python
point = (3, 0)

match point:
    case (0, 0):
        print("Origin")
    case (x, 0):
        print(f"On X-axis at x={x}")
    case (0, y):
        print(f"On Y-axis at y={y}")
    case (x, y):
        print(f"Point at ({x}, {y})")
```

```
On X-axis at x=3
```

---

## Practical Examples

### Example 1: Check Even or Odd

```python
num = int(input("Enter a number: "))

if num % 2 == 0:
    print(f"{num} is Even")
else:
    print(f"{num} is Odd")
```

### Example 2: Largest of Three Numbers

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
c = int(input("Enter third number: "))

if a >= b and a >= c:
    print(f"Largest: {a}")
elif b >= a and b >= c:
    print(f"Largest: {b}")
else:
    print(f"Largest: {c}")
```

### Example 3: Leap Year Check

```python
year = int(input("Enter a year: "))

if (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0):
    print(f"{year} is a Leap Year")
else:
    print(f"{year} is NOT a Leap Year")
```

```mermaid
flowchart TD
    A[Enter Year] --> B{"Divisible by 4?"}
    B -->|No| F["Not Leap Year"]
    B -->|Yes| C{"Divisible by 100?"}
    C -->|No| E["Leap Year ✓"]
    C -->|Yes| D{"Divisible by 400?"}
    D -->|Yes| E
    D -->|No| F
```

### Example 4: Simple Calculator

```python
num1 = float(input("Enter first number: "))
op = input("Enter operator (+, -, *, /): ")
num2 = float(input("Enter second number: "))

if op == "+":
    print(f"Result: {num1 + num2}")
elif op == "-":
    print(f"Result: {num1 - num2}")
elif op == "*":
    print(f"Result: {num1 * num2}")
elif op == "/":
    if num2 != 0:
        print(f"Result: {num1 / num2}")
    else:
        print("Error: Cannot divide by zero!")
else:
    print("Invalid operator")
```

---

## The `pass` Statement

A placeholder that does nothing. Useful when you need a block but haven't written the code yet.

```python
age = 20

if age >= 18:
    pass  # TODO: add logic later
else:
    print("Minor")
```

---

## Summary

| Statement        | Usage                                    |
|------------------|------------------------------------------|
| `if`             | Execute code if condition is True        |
| `if-else`        | Two-way decision                         |
| `if-elif-else`   | Multiple conditions                      |
| Nested `if`      | Decision inside another decision         |
| Ternary          | `x if condition else y` (one-liner)      |
| `match-case`     | Pattern matching (Python 3.10+)          |
| `pass`           | Placeholder — does nothing               |

---

**Previous:** [← 05 - Input and Output](05_Input_and_Output.md)
**Next:** [07 - Loops →](07_Loops.md)
