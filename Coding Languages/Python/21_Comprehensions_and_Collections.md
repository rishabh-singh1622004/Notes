# 21 - Comprehensions and Advanced Collections

## Comprehensions

Comprehensions are a concise way to create collections in a single line. Python supports comprehensions for **lists**, **dictionaries**, **sets**, and **generators**.

---

## List Comprehension

```python
# Syntax: [expression for item in iterable if condition]

# Basic — squares of 1 to 5
squares = [x**2 for x in range(1, 6)]
print(squares)  # [1, 4, 9, 16, 25]

# With condition — even numbers only
evens = [x for x in range(20) if x % 2 == 0]
print(evens)  # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

# With if-else
labels = ["Even" if x % 2 == 0 else "Odd" for x in range(5)]
print(labels)  # ['Even', 'Odd', 'Even', 'Odd', 'Even']

# Transforming strings
names = ["alice", "bob", "charlie"]
upper = [name.upper() for name in names]
print(upper)  # ['ALICE', 'BOB', 'CHARLIE']

# Flattening a 2D list
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flat = [num for row in matrix for num in row]
print(flat)  # [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

```mermaid
flowchart LR
    A["[x**2 for x in range(1,6)]"] --> B["x=1 → 1\nx=2 → 4\nx=3 → 9\nx=4 → 16\nx=5 → 25"]
    B --> C["[1, 4, 9, 16, 25]"]
```

### Nested Comprehension

```python
# Create a 3x3 matrix
matrix = [[i * 3 + j + 1 for j in range(3)] for i in range(3)]
print(matrix)
# [[1, 2, 3],
#  [4, 5, 6],
#  [7, 8, 9]]

# Transpose a matrix
transposed = [[row[i] for row in matrix] for i in range(3)]
print(transposed)
# [[1, 4, 7],
#  [2, 5, 8],
#  [3, 6, 9]]
```

---

## Dictionary Comprehension

```python
# Syntax: {key: value for item in iterable if condition}

# Squares dictionary
squares = {x: x**2 for x in range(1, 6)}
print(squares)  # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

# From two lists
keys = ["name", "age", "city"]
values = ["Alice", 25, "Mumbai"]
person = {k: v for k, v in zip(keys, values)}
print(person)  # {'name': 'Alice', 'age': 25, 'city': 'Mumbai'}

# Filter dictionary
scores = {"Alice": 90, "Bob": 55, "Charlie": 78, "Diana": 42}
passed = {name: score for name, score in scores.items() if score >= 60}
print(passed)  # {'Alice': 90, 'Charlie': 78}

# Swap keys and values
original = {"a": 1, "b": 2, "c": 3}
swapped = {v: k for k, v in original.items()}
print(swapped)  # {1: 'a', 2: 'b', 3: 'c'}

# Word frequency counter
sentence = "the cat sat on the mat the cat"
word_count = {word: sentence.split().count(word) for word in set(sentence.split())}
print(word_count)  # {'the': 3, 'cat': 2, 'sat': 1, 'on': 1, 'mat': 1}
```

---

## Set Comprehension

```python
# Syntax: {expression for item in iterable if condition}

# Unique squares
squares = {x**2 for x in range(-3, 4)}
print(squares)  # {0, 1, 4, 9}

# Unique first letters
names = ["Alice", "Bob", "Anna", "Charlie", "Amy"]
first_letters = {name[0] for name in names}
print(first_letters)  # {'A', 'B', 'C'}
```

---

## Generator Expression

```python
# Syntax: (expression for item in iterable if condition)
# Uses () instead of []

# Generator expression — lazy evaluation
gen = (x**2 for x in range(1000000))
# Uses almost no memory!

# Use with functions
total = sum(x**2 for x in range(100))
print(total)  # 328350

# Find first match
names = ["alice", "bob", "charlie"]
first_long = next((n for n in names if len(n) > 4), None)
print(first_long)  # alice
```

---

## Comprehension Comparison

| Type       | Syntax                        | Returns      |
|------------|-------------------------------|--------------|
| List       | `[expr for x in iter]`       | `list`       |
| Dict       | `{k: v for x in iter}`      | `dict`       |
| Set        | `{expr for x in iter}`      | `set`        |
| Generator  | `(expr for x in iter)`      | `generator`  |

---

## Advanced Collections (`collections` Module)

Python's `collections` module provides specialized data structures.

### `Counter` — Count Things

```python
from collections import Counter

# Count characters
text = "mississippi"
count = Counter(text)
print(count)  # Counter({'s': 4, 'i': 4, 'p': 2, 'm': 1})

# Count words
words = "the cat sat on the mat the cat".split()
word_count = Counter(words)
print(word_count)  # Counter({'the': 3, 'cat': 2, 'sat': 1, 'on': 1, 'mat': 1})

# Most common
print(word_count.most_common(2))  # [('the', 3), ('cat', 2)]

# Arithmetic with Counters
c1 = Counter("aabbc")
c2 = Counter("abcdd")
print(c1 + c2)  # Counter({'a': 3, 'b': 3, 'c': 2, 'd': 2})
print(c1 - c2)  # Counter({'a': 1, 'b': 1})
```

### `defaultdict` — Dictionary with Default Values

```python
from collections import defaultdict

# Regular dict raises KeyError for missing keys
# defaultdict returns a default value instead

# Default int (0)
word_count = defaultdict(int)
for word in "the cat sat on the mat".split():
    word_count[word] += 1
print(dict(word_count))  # {'the': 2, 'cat': 1, 'sat': 1, 'on': 1, 'mat': 1}

# Default list
grouped = defaultdict(list)
students = [("A", "Alice"), ("B", "Bob"), ("A", "Anna"), ("B", "Ben")]
for grade, name in students:
    grouped[grade].append(name)
print(dict(grouped))  # {'A': ['Alice', 'Anna'], 'B': ['Bob', 'Ben']}
```

### `namedtuple` — Readable Tuples

```python
from collections import namedtuple

# Create a named tuple class
Point = namedtuple("Point", ["x", "y"])
Color = namedtuple("Color", "red green blue")

p = Point(3, 4)
print(p.x, p.y)       # 3 4
print(p[0], p[1])     # 3 4 (still works like a tuple)

c = Color(255, 128, 0)
print(c.red)           # 255

# Use in real scenario
Student = namedtuple("Student", ["name", "age", "grade"])
s = Student("Alice", 25, "A")
print(f"{s.name} got grade {s.grade}")  # Alice got grade A
```

### `deque` — Double-Ended Queue

Fast appends and pops from **both ends** (unlike lists which are slow at the beginning).

```python
from collections import deque

# Create deque
d = deque([1, 2, 3, 4, 5])

# Add to both ends
d.append(6)        # add to right
d.appendleft(0)    # add to left
print(d)            # deque([0, 1, 2, 3, 4, 5, 6])

# Remove from both ends
d.pop()             # remove from right → 6
d.popleft()         # remove from left → 0
print(d)            # deque([1, 2, 3, 4, 5])

# Rotate
d.rotate(2)         # rotate right by 2
print(d)            # deque([4, 5, 1, 2, 3])

d.rotate(-2)        # rotate left by 2
print(d)            # deque([1, 2, 3, 4, 5])

# Fixed-size deque (auto-removes old items)
recent = deque(maxlen=3)
recent.append("a")
recent.append("b")
recent.append("c")
recent.append("d")  # "a" is automatically removed
print(recent)        # deque(['b', 'c', 'd'], maxlen=3)
```

### `OrderedDict` — Ordered Dictionary

```python
from collections import OrderedDict

# In Python 3.7+, regular dicts are already ordered
# OrderedDict is still useful for:
# - Equality comparison considers order
# - move_to_end() method

od = OrderedDict()
od["b"] = 2
od["a"] = 1
od["c"] = 3

od.move_to_end("b")     # move 'b' to the end
print(od)                 # OrderedDict([('a', 1), ('c', 3), ('b', 2)])

od.move_to_end("c", last=False)  # move 'c' to the beginning
print(od)                 # OrderedDict([('c', 3), ('a', 1), ('b', 2)])
```

### `ChainMap` — Combine Multiple Dicts

```python
from collections import ChainMap

defaults = {"color": "blue", "size": "medium", "font": "Arial"}
user_prefs = {"color": "red", "size": "large"}

config = ChainMap(user_prefs, defaults)
print(config["color"])   # red (user_prefs takes priority)
print(config["font"])    # Arial (falls back to defaults)
```

---

## Comparison of Collections

```mermaid
graph TD
    A["Python Collections"] --> B["Built-in"]
    A --> C["collections Module"]
    B --> B1["list — ordered, mutable"]
    B --> B2["tuple — ordered, immutable"]
    B --> B3["dict — key-value pairs"]
    B --> B4["set — unique values"]
    C --> C1["Counter — count items"]
    C --> C2["defaultdict — dict with defaults"]
    C --> C3["namedtuple — readable tuples"]
    C --> C4["deque — double-ended queue"]
    C --> C5["OrderedDict — ordered dict"]
    C --> C6["ChainMap — merged dicts"]
```

---

## Summary

| Feature             | Example                              | Description                      |
|---------------------|--------------------------------------|----------------------------------|
| List comp           | `[x**2 for x in range(5)]`         | Create list from expression      |
| Dict comp           | `{k: v for k, v in items}`         | Create dict from expression      |
| Set comp            | `{x**2 for x in range(5)}`         | Create set from expression       |
| Gen expr            | `(x**2 for x in range(5))`         | Lazy generator                   |
| `Counter`           | `Counter("hello")`                   | Count occurrences                |
| `defaultdict`       | `defaultdict(int)`                   | Dict with default values         |
| `namedtuple`        | `Point = namedtuple("Point", "x y")`| Tuple with named fields         |
| `deque`             | `deque([1, 2, 3])`                  | Fast double-ended operations     |
| `OrderedDict`       | `OrderedDict()`                      | Order-aware dict                 |
| `ChainMap`          | `ChainMap(dict1, dict2)`            | Layered dict lookup              |

---

**Previous:** [← 20 - Regular Expressions](20_Regular_Expressions.md)
**Next:** [22 - Date, Time, and Math →](22_Date_Time_Math.md)
