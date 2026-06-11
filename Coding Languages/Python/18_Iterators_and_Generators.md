# 18 - Iterators and Generators

## What is an Iterator?

An **iterator** is an object that produces one value at a time. Instead of storing all values in memory, it generates them on demand — making it very memory-efficient.

```mermaid
flowchart LR
    A["Iterator"] -->|"next()"| B["Value 1"]
    A -->|"next()"| C["Value 2"]
    A -->|"next()"| D["Value 3"]
    A -->|"next()"| E["StopIteration"]
```

### How Iteration Works

Every `for` loop in Python uses iterators behind the scenes!

```python
# This for loop...
for item in [1, 2, 3]:
    print(item)

# ...is actually doing this:
my_list = [1, 2, 3]
iterator = iter(my_list)     # create iterator
print(next(iterator))        # 1
print(next(iterator))        # 2
print(next(iterator))        # 3
# next(iterator)             # ❌ StopIteration error
```

### `iter()` and `next()`

```python
nums = [10, 20, 30]
it = iter(nums)

print(next(it))  # 10
print(next(it))  # 20
print(next(it))  # 30
# print(next(it))  # StopIteration error!

# Use default value to avoid error
it2 = iter([1, 2])
print(next(it2, "Done"))  # 1
print(next(it2, "Done"))  # 2
print(next(it2, "Done"))  # Done (no error!)
```

---

## Creating Custom Iterators

To make your own iterator, implement `__iter__()` and `__next__()`.

```python
class CountUp:
    def __init__(self, start, end):
        self.current = start
        self.end = end
    
    def __iter__(self):
        return self  # the iterator object itself
    
    def __next__(self):
        if self.current > self.end:
            raise StopIteration
        value = self.current
        self.current += 1
        return value

# Usage
counter = CountUp(1, 5)
for num in counter:
    print(num, end=" ")
# Output: 1 2 3 4 5
```

### Example: Fibonacci Iterator

```python
class Fibonacci:
    def __init__(self, limit):
        self.limit = limit
        self.a = 0
        self.b = 1
        self.count = 0
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.count >= self.limit:
            raise StopIteration
        value = self.a
        self.a, self.b = self.b, self.a + self.b
        self.count += 1
        return value

for num in Fibonacci(10):
    print(num, end=" ")
# Output: 0 1 1 2 3 5 8 13 21 34
```

---

## What is a Generator?

A **generator** is a simpler way to create iterators. Instead of a whole class, you write a function with `yield`.

```python
def count_up(start, end):
    current = start
    while current <= end:
        yield current     # pause and return value
        current += 1      # resume from here next time

for num in count_up(1, 5):
    print(num, end=" ")
# Output: 1 2 3 4 5
```

### `yield` vs `return`

```mermaid
flowchart TD
    subgraph "return"
        A["Function runs"] --> B["return value"]
        B --> C["Function ends forever"]
    end
    subgraph "yield"
        D["Function runs"] --> E["yield value"]
        E --> F["Function pauses"]
        F -->|"next()"| G["Function resumes"]
        G --> E
    end
```

| Feature    | `return`                    | `yield`                        |
|------------|-----------------------------|---------------------------------|
| Stops      | Ends function permanently   | Pauses function temporarily     |
| Returns    | Single value                | Multiple values (one at a time) |
| Memory     | Stores all values           | Generates on demand             |
| Creates    | Regular function            | Generator                       |

```python
# return — calculates ALL values at once
def get_squares_list(n):
    result = []
    for i in range(n):
        result.append(i ** 2)
    return result

# yield — generates values ONE at a time
def get_squares_gen(n):
    for i in range(n):
        yield i ** 2

# Both produce the same results
print(list(get_squares_list(5)))  # [0, 1, 4, 9, 16]
print(list(get_squares_gen(5)))   # [0, 1, 4, 9, 16]

# But the generator uses much less memory for large sequences!
```

---

## Generator Examples

### Fibonacci Generator

```python
def fibonacci(limit):
    a, b = 0, 1
    for _ in range(limit):
        yield a
        a, b = b, a + b

for num in fibonacci(10):
    print(num, end=" ")
# Output: 0 1 1 2 3 5 8 13 21 34
```

### Infinite Generator

```python
def infinite_counter(start=0):
    num = start
    while True:
        yield num
        num += 1

# Use with caution — always break!
counter = infinite_counter(1)
for num in counter:
    if num > 5:
        break
    print(num, end=" ")
# Output: 1 2 3 4 5
```

### Reading Large Files

```python
def read_large_file(filepath):
    with open(filepath, "r") as file:
        for line in file:
            yield line.strip()

# Process line by line — doesn't load entire file into memory
for line in read_large_file("huge_file.txt"):
    if "error" in line.lower():
        print(line)
```

---

## Generator Expressions

A compact way to create generators — like list comprehensions but with `()` instead of `[]`.

```python
# List comprehension — creates entire list in memory
squares_list = [x**2 for x in range(1000000)]

# Generator expression — creates values on demand
squares_gen = (x**2 for x in range(1000000))

print(type(squares_list))  # <class 'list'>
print(type(squares_gen))   # <class 'generator'>

# Generator uses almost no memory!
import sys
print(sys.getsizeof(squares_list))  # ~8 MB
print(sys.getsizeof(squares_gen))   # ~200 bytes!
```

### Using Generator Expressions

```python
# Sum of squares (no intermediate list needed)
total = sum(x**2 for x in range(100))
print(total)  # 328350

# Find first match
names = ["alice", "bob", "charlie", "diana"]
first_long = next((name for name in names if len(name) > 4), None)
print(first_long)  # alice

# Check if any/all
numbers = [2, 4, 6, 8, 10]
all_even = all(n % 2 == 0 for n in numbers)
print(all_even)  # True
```

---

## `yield from` — Delegate to Another Generator

```python
def numbers():
    yield from range(3)       # yields 0, 1, 2

def letters():
    yield from "abc"          # yields 'a', 'b', 'c'

def combined():
    yield from numbers()
    yield from letters()

print(list(combined()))  # [0, 1, 2, 'a', 'b', 'c']
```

---

## Built-in Iterator Tools (`itertools`)

```python
import itertools

# count — infinite counter
for i in itertools.count(10, 2):  # start=10, step=2
    if i > 20:
        break
    print(i, end=" ")  # 10 12 14 16 18 20

# cycle — repeat infinitely
colors = itertools.cycle(["red", "green", "blue"])
for i, color in enumerate(colors):
    if i >= 6:
        break
    print(color, end=" ")  # red green blue red green blue

# repeat — repeat a value
for x in itertools.repeat("Hello", 3):
    print(x)  # Hello Hello Hello

# chain — combine iterators
combined = itertools.chain([1, 2], [3, 4], [5, 6])
print(list(combined))  # [1, 2, 3, 4, 5, 6]

# islice — slice an iterator
first_five = itertools.islice(range(100), 5)
print(list(first_five))  # [0, 1, 2, 3, 4]

# zip_longest — zip with fill value
a = [1, 2, 3]
b = ["a", "b"]
print(list(itertools.zip_longest(a, b, fillvalue="?")))
# [(1, 'a'), (2, 'b'), (3, '?')]
```

---

## Summary

| Concept              | Example                              | Description                       |
|----------------------|--------------------------------------|-----------------------------------|
| `iter()`             | `it = iter([1,2,3])`               | Create an iterator                |
| `next()`             | `next(it)`                           | Get next value                    |
| Custom iterator      | `__iter__()` + `__next__()`         | Class-based iterator              |
| Generator function   | `def gen(): yield value`            | Function with `yield`             |
| Generator expression | `(x**2 for x in range(10))`        | Compact generator                 |
| `yield`              | Pause and produce value              | Lazy evaluation                   |
| `yield from`         | Delegate to sub-generator           | Chain generators                  |
| `itertools`          | `count`, `cycle`, `chain`, etc.     | Built-in iterator utilities       |
| Memory efficiency    | Generators >> Lists                  | Generate on demand                |

---

**Previous:** [← 17 - OOP Advanced](17_OOP_Advanced.md)
**Next:** [19 - Decorators →](19_Decorators.md)
