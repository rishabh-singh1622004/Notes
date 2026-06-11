# 08 - Lists

## What is a List?

A **list** is an ordered, mutable (changeable) collection that can hold items of any type. Lists are one of the most used data structures in Python.

```python
fruits = ["apple", "banana", "cherry"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True, None]
empty = []
```

### Key Properties of Lists

```mermaid
graph LR
    A[Python List] --> B["Ordered\n(items have positions)"]
    A --> C["Mutable\n(can be changed)"]
    A --> D["Allows Duplicates\n([1, 1, 2])"]
    A --> E["Any Data Type\n([1, 'hi', True])"]
```

---

## Creating Lists

```python
# Direct creation
colors = ["red", "green", "blue"]

# From range
nums = list(range(1, 6))   # [1, 2, 3, 4, 5]

# From string
chars = list("hello")      # ['h', 'e', 'l', 'l', 'o']

# Empty list
empty1 = []
empty2 = list()

# Repeated values
zeros = [0] * 5             # [0, 0, 0, 0, 0]
```

---

## Accessing Elements

### Indexing

```python
fruits = ["apple", "banana", "cherry", "date"]

print(fruits[0])    # apple    (first item)
print(fruits[1])    # banana   (second item)
print(fruits[-1])   # date     (last item)
print(fruits[-2])   # cherry   (second to last)
```

```
Index:     0        1        2        3
         apple   banana   cherry   date
        -4       -3       -2       -1
```

### Slicing

```python
nums = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

print(nums[2:5])     # [2, 3, 4]
print(nums[:4])      # [0, 1, 2, 3]
print(nums[6:])      # [6, 7, 8, 9]
print(nums[::2])     # [0, 2, 4, 6, 8]    (every 2nd)
print(nums[::-1])    # [9, 8, 7, ..., 0]  (reversed)
print(nums[1:8:2])   # [1, 3, 5, 7]
```

---

## Modifying Lists

### Change an Element

```python
fruits = ["apple", "banana", "cherry"]
fruits[1] = "blueberry"
print(fruits)  # ['apple', 'blueberry', 'cherry']
```

### Change a Slice

```python
nums = [1, 2, 3, 4, 5]
nums[1:4] = [20, 30, 40]
print(nums)  # [1, 20, 30, 40, 5]
```

---

## Adding Elements

| Method               | Description                    | Example                       |
|----------------------|--------------------------------|-------------------------------|
| `append(x)`          | Add to the **end**             | `lst.append("new")`           |
| `insert(i, x)`       | Insert at position `i`         | `lst.insert(0, "first")`     |
| `extend(iterable)`   | Add multiple items             | `lst.extend([4, 5, 6])`      |
| `+` operator         | Concatenate lists              | `lst1 + lst2`                 |

```python
fruits = ["apple", "banana"]

# append — add to end
fruits.append("cherry")
print(fruits)  # ['apple', 'banana', 'cherry']

# insert — add at specific position
fruits.insert(1, "blueberry")
print(fruits)  # ['apple', 'blueberry', 'banana', 'cherry']

# extend — add multiple items
fruits.extend(["date", "elderberry"])
print(fruits)  # ['apple', 'blueberry', 'banana', 'cherry', 'date', 'elderberry']

# + operator — creates a NEW list
new_list = fruits + ["fig"]
```

> **`append` vs `extend`:**

```python
a = [1, 2]
a.append([3, 4])    # adds list as single item
print(a)             # [1, 2, [3, 4]]

b = [1, 2]
b.extend([3, 4])    # adds items individually
print(b)             # [1, 2, 3, 4]
```

---

## Removing Elements

| Method            | Description                              |
|-------------------|------------------------------------------|
| `remove(x)`       | Remove first occurrence of value `x`     |
| `pop(i)`          | Remove and return item at index `i`      |
| `pop()`           | Remove and return last item              |
| `del lst[i]`      | Delete item at index `i`                 |
| `clear()`         | Remove all items                         |

```python
fruits = ["apple", "banana", "cherry", "banana"]

# remove — by value (first occurrence only)
fruits.remove("banana")
print(fruits)  # ['apple', 'cherry', 'banana']

# pop — by index (returns the removed item)
removed = fruits.pop(1)
print(removed)  # cherry
print(fruits)   # ['apple', 'banana']

# pop without index — removes last item
last = fruits.pop()
print(last)     # banana
print(fruits)   # ['apple']

# del — delete by index or slice
nums = [1, 2, 3, 4, 5]
del nums[0]
print(nums)   # [2, 3, 4, 5]
del nums[1:3]
print(nums)   # [2, 5]

# clear — remove everything
nums.clear()
print(nums)   # []
```

---

## List Methods

| Method          | Description                               | Example                    |
|-----------------|-------------------------------------------|----------------------------|
| `sort()`        | Sort in place                             | `lst.sort()`               |
| `sorted()`      | Return new sorted list                    | `sorted(lst)`              |
| `reverse()`     | Reverse in place                          | `lst.reverse()`            |
| `index(x)`      | Find index of value `x`                   | `lst.index("apple")`       |
| `count(x)`      | Count occurrences of `x`                  | `lst.count(3)`             |
| `copy()`        | Create a shallow copy                     | `new = lst.copy()`         |
| `len()`         | Number of items                           | `len(lst)`                 |
| `min()` / `max()`| Smallest / Largest item                  | `min(lst)`, `max(lst)`     |
| `sum()`         | Sum of all items (numbers)                | `sum(lst)`                 |

```python
nums = [3, 1, 4, 1, 5, 9, 2, 6]

# Sorting
nums.sort()
print(nums)  # [1, 1, 2, 3, 4, 5, 6, 9]

nums.sort(reverse=True)
print(nums)  # [9, 6, 5, 4, 3, 2, 1, 1]

# sorted() — returns new list, doesn't change original
original = [3, 1, 2]
new = sorted(original)
print(original)  # [3, 1, 2] (unchanged)
print(new)       # [1, 2, 3]

# Reverse
nums = [1, 2, 3]
nums.reverse()
print(nums)  # [3, 2, 1]

# Index, Count
fruits = ["apple", "banana", "cherry", "banana"]
print(fruits.index("banana"))  # 1 (first occurrence)
print(fruits.count("banana"))  # 2

# Math functions
numbers = [10, 20, 30, 40, 50]
print(len(numbers))  # 5
print(min(numbers))  # 10
print(max(numbers))  # 50
print(sum(numbers))  # 150
```

---

## List Comprehension

A short and powerful way to create lists.

```python
# Syntax: [expression for item in iterable if condition]

# Create a list of squares
squares = [x**2 for x in range(1, 6)]
print(squares)  # [1, 4, 9, 16, 25]

# Even numbers only
evens = [x for x in range(10) if x % 2 == 0]
print(evens)  # [0, 2, 4, 6, 8]

# Convert to uppercase
names = ["alice", "bob", "charlie"]
upper_names = [name.upper() for name in names]
print(upper_names)  # ['ALICE', 'BOB', 'CHARLIE']

# With if-else
labels = ["Even" if x % 2 == 0 else "Odd" for x in range(5)]
print(labels)  # ['Even', 'Odd', 'Even', 'Odd', 'Even']
```

```mermaid
flowchart LR
    A["[x**2 for x in range(1,6)]"] --> B["x=1 → 1"]
    A --> C["x=2 → 4"]
    A --> D["x=3 → 9"]
    A --> E["x=4 → 16"]
    A --> F["x=5 → 25"]
    B & C & D & E & F --> G["[1, 4, 9, 16, 25]"]
```

---

## Iterating Over Lists

```python
fruits = ["apple", "banana", "cherry"]

# Simple loop
for fruit in fruits:
    print(fruit)

# With index using enumerate
for i, fruit in enumerate(fruits):
    print(f"{i}: {fruit}")

# Using while loop
i = 0
while i < len(fruits):
    print(fruits[i])
    i += 1
```

---

## Checking if Item Exists

```python
fruits = ["apple", "banana", "cherry"]

print("banana" in fruits)      # True
print("grape" in fruits)       # False
print("grape" not in fruits)   # True

if "apple" in fruits:
    print("Yes, apple is in the list!")
```

---

## Copying Lists

```python
# ❌ Wrong way — both point to the same list
a = [1, 2, 3]
b = a
b.append(4)
print(a)  # [1, 2, 3, 4] — 'a' also changed!

# ✅ Correct ways — create independent copies
a = [1, 2, 3]
b = a.copy()        # Method 1
c = list(a)          # Method 2
d = a[:]             # Method 3

b.append(4)
print(a)  # [1, 2, 3] — unchanged
print(b)  # [1, 2, 3, 4]
```

```mermaid
flowchart TD
    subgraph "b = a (Wrong)"
        A1["a"] --> OBJ1["[1, 2, 3]"]
        B1["b"] --> OBJ1
    end
    subgraph "b = a.copy() (Correct)"
        A2["a"] --> OBJ2["[1, 2, 3]"]
        B2["b"] --> OBJ3["[1, 2, 3]"]
    end
```

---

## Nested Lists (2D Lists)

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print(matrix[0])       # [1, 2, 3]  (first row)
print(matrix[1][2])    # 6          (row 1, column 2)
print(matrix[2][0])    # 7          (row 2, column 0)

# Loop through 2D list
for row in matrix:
    for item in row:
        print(item, end=" ")
    print()
```

```
1 2 3
4 5 6
7 8 9
```

---

## Useful Built-in Functions

```python
nums = [3, 1, 4, 1, 5]

print(len(nums))       # 5
print(min(nums))       # 1
print(max(nums))       # 5
print(sum(nums))       # 14
print(sorted(nums))    # [1, 1, 3, 4, 5]
print(list(reversed(nums)))  # [5, 1, 4, 1, 3]

# Check if all/any items satisfy a condition
print(all([True, True, False]))  # False (all must be True)
print(any([True, False, False])) # True  (at least one True)

# all/any with conditions
nums = [2, 4, 6, 8]
print(all(n % 2 == 0 for n in nums))  # True (all even)
print(any(n > 5 for n in nums))       # True (some > 5)
```

---

## Summary

| Operation       | Example                          | Description                    |
|-----------------|----------------------------------|--------------------------------|
| Create          | `[1, 2, 3]`                     | Create a list                  |
| Access          | `lst[0]`, `lst[-1]`             | Get element by index           |
| Slice           | `lst[1:3]`                      | Get a sub-list                 |
| Append          | `lst.append(x)`                 | Add to end                     |
| Insert          | `lst.insert(i, x)`              | Add at position                |
| Extend          | `lst.extend([4,5])`             | Add multiple items             |
| Remove          | `lst.remove(x)`                 | Remove by value                |
| Pop             | `lst.pop(i)`                    | Remove by index & return       |
| Sort            | `lst.sort()`                    | Sort in place                  |
| Reverse         | `lst.reverse()`                 | Reverse in place               |
| Comprehension   | `[x**2 for x in range(5)]`     | Create list from expression    |
| Copy            | `lst.copy()`                    | Create shallow copy            |
| Length           | `len(lst)`                      | Number of items                |
| Check           | `x in lst`                      | Check if item exists           |

---

**Previous:** [← 07 - Loops](07_Loops.md)
**Next:** [09 - Tuples →](09_Tuples.md)
