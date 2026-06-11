# 07 - Loops

## What are Loops?

Loops let you **repeat** a block of code multiple times. Instead of writing the same code 100 times, you write it once in a loop.

```mermaid
flowchart TD
    A[Start] --> B{Condition True?}
    B -->|Yes| C[Execute Code Block]
    C --> B
    B -->|No| D[Exit Loop]
```

Python has two types of loops: **`for`** and **`while`**.

---

## The `for` Loop

Used to iterate over a **sequence** (list, string, range, etc.).

```python
# Syntax
# for variable in sequence:
#     code to repeat

# Loop through a list
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)
```

```
apple
banana
cherry
```

### Looping Through a String

```python
for char in "Python":
    print(char, end=" ")
# Output: P y t h o n
```

### The `range()` Function

`range()` generates a sequence of numbers — perfect for loops.

```python
# range(stop) — 0 to stop-1
for i in range(5):
    print(i, end=" ")  # 0 1 2 3 4

print()

# range(start, stop) — start to stop-1
for i in range(2, 7):
    print(i, end=" ")  # 2 3 4 5 6

print()

# range(start, stop, step) — with custom step
for i in range(0, 10, 2):
    print(i, end=" ")  # 0 2 4 6 8

print()

# Counting backwards
for i in range(5, 0, -1):
    print(i, end=" ")  # 5 4 3 2 1
```

```mermaid
flowchart LR
    A["range(5)"] --> B["0, 1, 2, 3, 4"]
    C["range(2, 7)"] --> D["2, 3, 4, 5, 6"]
    E["range(0, 10, 2)"] --> F["0, 2, 4, 6, 8"]
    G["range(5, 0, -1)"] --> H["5, 4, 3, 2, 1"]
```

---

## The `while` Loop

Repeats as long as a **condition** is `True`.

```python
# Syntax
# while condition:
#     code to repeat

count = 1
while count <= 5:
    print(count, end=" ")
    count += 1  # Don't forget to update!
# Output: 1 2 3 4 5
```

> **Warning:** If you forget to update the condition variable, you get an **infinite loop**!

```python
# ❌ Infinite loop — NEVER do this!
# while True:
#     print("This never stops!")

# ✅ Controlled infinite loop with break
while True:
    answer = input("Type 'quit' to exit: ")
    if answer == "quit":
        break
```

---

## `break` Statement

**Exits** the loop immediately.

```python
for i in range(10):
    if i == 5:
        break  # stop when i is 5
    print(i, end=" ")
# Output: 0 1 2 3 4
```

```mermaid
flowchart TD
    A["for i in range(10)"] --> B{"i == 5?"}
    B -->|Yes| C["break → Exit Loop"]
    B -->|No| D["print(i)"]
    D --> A
```

### Practical Example: Search for an Item

```python
names = ["Alice", "Bob", "Charlie", "Diana"]
search = "Charlie"

for name in names:
    if name == search:
        print(f"Found {search}!")
        break
else:
    print(f"{search} not found.")
```

---

## `continue` Statement

**Skips** the current iteration and moves to the next one.

```python
for i in range(7):
    if i == 3:
        continue  # skip 3
    print(i, end=" ")
# Output: 0 1 2 4 5 6
```

```mermaid
flowchart TD
    A["for i in range(7)"] --> B{"i == 3?"}
    B -->|Yes| C["continue → Skip"]
    C --> A
    B -->|No| D["print(i)"]
    D --> A
```

### Practical Example: Skip Negative Numbers

```python
numbers = [1, -2, 3, -4, 5, -6]

for num in numbers:
    if num < 0:
        continue  # skip negative numbers
    print(num, end=" ")
# Output: 1 3 5
```

---

## `pass` Statement

Does nothing — acts as a placeholder.

```python
for i in range(5):
    if i == 3:
        pass  # TODO: handle this case later
    print(i, end=" ")
# Output: 0 1 2 3 4 (pass doesn't skip!)
```

---

## `else` with Loops

Python allows an `else` block after a loop. It runs **only if the loop completed without `break`**.

```python
# Loop without break — else runs
for i in range(5):
    print(i, end=" ")
else:
    print("\nLoop completed!")
# Output: 0 1 2 3 4
#         Loop completed!

# Loop with break — else does NOT run
for i in range(5):
    if i == 3:
        break
    print(i, end=" ")
else:
    print("\nLoop completed!")
# Output: 0 1 2
```

### Practical Use: Check for Prime Number

```python
num = 17

if num < 2:
    print("Not prime")
else:
    for i in range(2, int(num ** 0.5) + 1):
        if num % i == 0:
            print(f"{num} is not prime")
            break
    else:
        print(f"{num} is prime!")
# Output: 17 is prime!
```

---

## Nested Loops

A loop inside another loop.

```python
# Multiplication table
for i in range(1, 4):
    for j in range(1, 4):
        print(f"{i} x {j} = {i*j}", end="\t")
    print()  # new line after each row
```

```
1 x 1 = 1	1 x 2 = 2	1 x 3 = 3
2 x 1 = 2	2 x 2 = 4	2 x 3 = 6
3 x 1 = 3	3 x 2 = 6	3 x 3 = 9
```

### Pattern Example: Right Triangle

```python
rows = 5
for i in range(1, rows + 1):
    print("*" * i)
```

```
*
**
***
****
*****
```

### Pattern Example: Pyramid

```python
rows = 5
for i in range(1, rows + 1):
    spaces = " " * (rows - i)
    stars = "*" * (2 * i - 1)
    print(spaces + stars)
```

```
    *
   ***
  *****
 *******
*********
```

---

## `enumerate()` — Index + Value

Get both the **index** and **value** while looping.

```python
fruits = ["apple", "banana", "cherry"]

for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")
```

```
0: apple
1: banana
2: cherry
```

```python
# Start index from 1
for index, fruit in enumerate(fruits, start=1):
    print(f"{index}. {fruit}")
```

```
1. apple
2. banana
3. cherry
```

---

## `zip()` — Loop Over Multiple Sequences

```python
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]

for name, age in zip(names, ages):
    print(f"{name} is {age} years old")
```

```
Alice is 25 years old
Bob is 30 years old
Charlie is 35 years old
```

---

## Practical Examples

### Example 1: Sum of Numbers

```python
total = 0
for i in range(1, 101):
    total += i
print(f"Sum of 1 to 100 = {total}")  # 5050
```

### Example 2: Fibonacci Series

```python
n = 10
a, b = 0, 1
for _ in range(n):
    print(a, end=" ")
    a, b = b, a + b
# Output: 0 1 1 2 3 5 8 13 21 34
```

### Example 3: Factorial

```python
num = 5
factorial = 1
for i in range(1, num + 1):
    factorial *= i
print(f"{num}! = {factorial}")  # 5! = 120
```

### Example 4: Number Guessing Game

```python
import random

secret = random.randint(1, 100)
attempts = 0

while True:
    guess = int(input("Guess a number (1-100): "))
    attempts += 1

    if guess < secret:
        print("Too low!")
    elif guess > secret:
        print("Too high!")
    else:
        print(f"You got it in {attempts} attempts!")
        break
```

---

## Summary

| Concept          | Example                          | Description                     |
|------------------|----------------------------------|---------------------------------|
| `for` loop       | `for i in range(5):`            | Iterate over a sequence         |
| `while` loop     | `while condition:`               | Repeat while condition is True  |
| `range()`        | `range(start, stop, step)`       | Generate number sequence        |
| `break`          | `break`                          | Exit the loop immediately       |
| `continue`       | `continue`                       | Skip to next iteration          |
| `pass`           | `pass`                           | Do nothing (placeholder)        |
| `else` on loop   | `for...else`, `while...else`     | Runs if no `break` occurred     |
| `enumerate()`    | `for i, val in enumerate(lst):`  | Get index + value               |
| `zip()`          | `for a, b in zip(x, y):`        | Loop multiple sequences         |

---

**Previous:** [← 06 - Control Flow](06_Control_Flow.md)
**Next:** [08 - Lists →](08_Lists.md)
