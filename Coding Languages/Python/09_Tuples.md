# 09 - Tuples

## What is a Tuple?

A **tuple** is an ordered, **immutable** (unchangeable) collection. Once created, you cannot add, remove, or change its elements.

```python
fruits = ("apple", "banana", "cherry")
numbers = (1, 2, 3, 4, 5)
mixed = (1, "hello", 3.14, True)
```

### List vs Tuple

```mermaid
graph TD
    A[Sequence Types] --> B["List [ ]"]
    A --> C["Tuple ( )"]
    B --> B1["Mutable ✓"]
    B --> B2["Slower"]
    B --> B3["More memory"]
    C --> C1["Immutable ✗"]
    C --> C2["Faster"]
    C --> C3["Less memory"]
```

| Feature      | List `[]`         | Tuple `()`         |
|--------------|-------------------|--------------------|
| Mutable      | Yes (can change)  | No (cannot change) |
| Syntax       | `[1, 2, 3]`      | `(1, 2, 3)`       |
| Speed        | Slower            | Faster             |
| Memory       | Uses more         | Uses less          |
| Use case     | Data that changes | Data that stays fixed |

---

## Creating Tuples

```python
# With parentheses
colors = ("red", "green", "blue")

# Without parentheses (packing)
coordinates = 10, 20, 30
print(type(coordinates))  # <class 'tuple'>

# Single element tuple — MUST include a comma!
single = (5,)     # ✅ This is a tuple
not_tuple = (5)   # ❌ This is just an integer!
print(type(single))     # <class 'tuple'>
print(type(not_tuple))  # <class 'int'>

# Empty tuple
empty = ()
empty2 = tuple()

# From other iterables
from_list = tuple([1, 2, 3])        # (1, 2, 3)
from_string = tuple("hello")        # ('h', 'e', 'l', 'l', 'o')
from_range = tuple(range(5))        # (0, 1, 2, 3, 4)
```

---

## Accessing Elements

Works exactly like lists — indexing and slicing.

```python
fruits = ("apple", "banana", "cherry", "date", "elderberry")

# Indexing
print(fruits[0])    # apple
print(fruits[-1])   # elderberry

# Slicing
print(fruits[1:3])   # ('banana', 'cherry')
print(fruits[:3])    # ('apple', 'banana', 'cherry')
print(fruits[2:])    # ('cherry', 'date', 'elderberry')
print(fruits[::-1])  # reversed tuple
```

---

## Tuples are Immutable!

You **cannot** modify a tuple after creation.

```python
fruits = ("apple", "banana", "cherry")

# ❌ These will all cause errors:
# fruits[0] = "grape"        # TypeError!
# fruits.append("date")      # AttributeError!
# del fruits[1]              # TypeError!
```

### Workaround: Convert to List

```python
fruits = ("apple", "banana", "cherry")

# Convert to list, modify, convert back
temp = list(fruits)
temp[0] = "grape"
temp.append("date")
fruits = tuple(temp)

print(fruits)  # ('grape', 'banana', 'cherry', 'date')
```

---

## Tuple Unpacking

Assign tuple values to individual variables in one line.

```python
# Basic unpacking
coordinates = (10, 20, 30)
x, y, z = coordinates
print(x)  # 10
print(y)  # 20
print(z)  # 30

# Swap variables using tuples
a, b = 10, 20
a, b = b, a
print(a, b)  # 20 10
```

### Extended Unpacking with `*`

```python
numbers = (1, 2, 3, 4, 5, 6, 7)

first, *middle, last = numbers
print(first)   # 1
print(middle)  # [2, 3, 4, 5, 6] — this is a list!
print(last)    # 7

first, second, *rest = numbers
print(first)   # 1
print(second)  # 2
print(rest)    # [3, 4, 5, 6, 7]
```

---

## Tuple Methods

Tuples have only **2** methods (because they are immutable):

```python
numbers = (1, 3, 5, 3, 7, 3, 9)

# count() — how many times a value appears
print(numbers.count(3))   # 3

# index() — find position of first occurrence
print(numbers.index(5))   # 2
print(numbers.index(3))   # 1 (first occurrence)
```

---

## Tuple Operations

```python
t1 = (1, 2, 3)
t2 = (4, 5, 6)

# Concatenation
t3 = t1 + t2
print(t3)  # (1, 2, 3, 4, 5, 6)

# Repetition
t4 = t1 * 3
print(t4)  # (1, 2, 3, 1, 2, 3, 1, 2, 3)

# Membership
print(2 in t1)       # True
print(9 not in t1)   # True

# Length
print(len(t1))   # 3

# Min, Max, Sum
print(min(t1))   # 1
print(max(t1))   # 3
print(sum(t1))   # 6
```

---

## Iterating Over Tuples

```python
colors = ("red", "green", "blue")

# Simple loop
for color in colors:
    print(color)

# With index
for i, color in enumerate(colors):
    print(f"{i}: {color}")

# Looping with zip
names = ("Alice", "Bob")
ages = (25, 30)
for name, age in zip(names, ages):
    print(f"{name} is {age}")
```

---

## Nested Tuples

```python
students = (
    ("Alice", 90),
    ("Bob", 85),
    ("Charlie", 92)
)

for name, score in students:
    print(f"{name}: {score}")

# Access nested elements
print(students[0])      # ('Alice', 90)
print(students[0][0])   # Alice
print(students[0][1])   # 90
```

---

## When to Use Tuples?

Use tuples when:

1. **Data shouldn't change** — coordinates, RGB colors, dates
2. **Dictionary keys** — tuples can be keys, lists cannot
3. **Function return values** — functions can return multiple values as tuples
4. **Performance matters** — tuples are faster than lists

```python
# Coordinates (shouldn't change)
location = (28.6139, 77.2090)

# RGB Color
red = (255, 0, 0)

# Dictionary with tuple keys
grid = {
    (0, 0): "start",
    (1, 2): "obstacle",
    (3, 4): "end"
}

# Function returning multiple values
def get_name_and_age():
    return "Alice", 25  # returns a tuple

name, age = get_name_and_age()
print(name, age)  # Alice 25
```

---

## Summary

| Feature         | Example                     | Description                     |
|-----------------|-----------------------------|---------------------------------|
| Create          | `(1, 2, 3)` or `1, 2, 3`  | Ordered, immutable collection   |
| Single item     | `(5,)` — comma required!   | Single-element tuple            |
| Access          | `t[0]`, `t[-1]`            | Same as lists                   |
| Slice           | `t[1:3]`                   | Same as lists                   |
| Unpack          | `a, b, c = (1, 2, 3)`     | Assign to variables             |
| Extended unpack | `first, *rest = tuple`     | `*` collects remaining          |
| `count()`       | `t.count(3)`               | Count occurrences               |
| `index()`       | `t.index(5)`               | Find position                   |
| Concatenate     | `t1 + t2`                  | Join tuples                     |
| Immutable       | Cannot change after creation| Main difference from lists     |

---

**Previous:** [← 08 - Lists](08_Lists.md)
**Next:** [10 - Sets →](10_Sets.md)
