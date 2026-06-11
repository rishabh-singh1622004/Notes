# 11 - Dictionaries

## What is a Dictionary?

A **dictionary** stores data as **key-value pairs**. Think of it like a real dictionary: you look up a **word** (key) to find its **definition** (value).

```python
student = {
    "name": "Alice",
    "age": 25,
    "grade": "A"
}
```

```mermaid
graph LR
    subgraph "Dictionary: student"
        A["'name'"] --> A1["'Alice'"]
        B["'age'"] --> B1["25"]
        C["'grade'"] --> C1["'A'"]
    end
    style A fill:#4CAF50,color:#fff
    style B fill:#4CAF50,color:#fff
    style C fill:#4CAF50,color:#fff
```

### Key Properties

- **Ordered** (Python 3.7+) — items maintain insertion order
- **Mutable** — can add, change, and remove items
- **Keys must be unique** — no duplicate keys
- **Keys must be immutable** — strings, numbers, tuples (not lists)
- **Values can be anything** — any data type

---

## Creating Dictionaries

```python
# Using curly braces
person = {
    "name": "Alice",
    "age": 25,
    "city": "Mumbai"
}

# Using dict() constructor
person = dict(name="Alice", age=25, city="Mumbai")

# Empty dictionary
empty = {}
empty2 = dict()

# From list of tuples
pairs = [("a", 1), ("b", 2), ("c", 3)]
d = dict(pairs)
print(d)  # {'a': 1, 'b': 2, 'c': 3}

# Using fromkeys() — same value for all keys
keys = ["name", "age", "city"]
d = dict.fromkeys(keys, "unknown")
print(d)  # {'name': 'unknown', 'age': 'unknown', 'city': 'unknown'}
```

---

## Accessing Values

```python
student = {"name": "Alice", "age": 25, "grade": "A"}

# Using square brackets
print(student["name"])    # Alice
print(student["age"])     # 25
# print(student["email"]) # ❌ KeyError!

# Using get() — safer, returns None if key doesn't exist
print(student.get("name"))     # Alice
print(student.get("email"))    # None (no error!)
print(student.get("email", "N/A"))  # N/A (custom default)
```

> **Always prefer `get()`** when you're not sure if the key exists.

---

## Adding and Updating

```python
student = {"name": "Alice", "age": 25}

# Add new key-value pair
student["grade"] = "A"
print(student)  # {'name': 'Alice', 'age': 25, 'grade': 'A'}

# Update existing value
student["age"] = 26
print(student)  # {'name': 'Alice', 'age': 26, 'grade': 'A'}

# Update multiple items at once
student.update({"age": 27, "city": "Mumbai"})
print(student)  # {'name': 'Alice', 'age': 27, 'grade': 'A', 'city': 'Mumbai'}
```

---

## Removing Items

```python
student = {"name": "Alice", "age": 25, "grade": "A", "city": "Mumbai"}

# pop() — remove by key, returns the value
age = student.pop("age")
print(age)       # 25
print(student)   # {'name': 'Alice', 'grade': 'A', 'city': 'Mumbai'}

# pop with default (no error if key missing)
email = student.pop("email", "Not found")
print(email)     # Not found

# popitem() — remove last inserted item
last = student.popitem()
print(last)      # ('city', 'Mumbai')

# del — delete by key
del student["grade"]
print(student)   # {'name': 'Alice'}

# clear() — remove all items
student.clear()
print(student)   # {}
```

---

## Dictionary Methods

| Method         | Description                              | Returns            |
|----------------|------------------------------------------|--------------------|
| `keys()`       | All keys                                 | dict_keys           |
| `values()`     | All values                               | dict_values          |
| `items()`      | All key-value pairs as tuples            | dict_items          |
| `get(key)`     | Value for key (None if missing)          | value or default    |
| `pop(key)`     | Remove key, return value                 | value               |
| `update(d)`    | Merge another dict                       | None                |
| `copy()`       | Shallow copy                             | new dict            |
| `setdefault()` | Get value; if missing, set and return    | value               |

```python
student = {"name": "Alice", "age": 25, "grade": "A"}

# keys(), values(), items()
print(student.keys())     # dict_keys(['name', 'age', 'grade'])
print(student.values())   # dict_values(['Alice', 25, 'A'])
print(student.items())    # dict_items([('name', 'Alice'), ('age', 25), ('grade', 'A')])

# setdefault() — get value, or set it if missing
print(student.setdefault("name", "Unknown"))   # Alice (already exists)
print(student.setdefault("email", "N/A"))      # N/A (added to dict)
print(student)  # {'name': 'Alice', 'age': 25, 'grade': 'A', 'email': 'N/A'}
```

---

## Looping Through Dictionaries

```python
student = {"name": "Alice", "age": 25, "grade": "A"}

# Loop through keys (default)
for key in student:
    print(key)
# name, age, grade

# Loop through values
for value in student.values():
    print(value)
# Alice, 25, A

# Loop through key-value pairs
for key, value in student.items():
    print(f"{key}: {value}")
# name: Alice
# age: 25
# grade: A
```

---

## Checking if Key Exists

```python
student = {"name": "Alice", "age": 25}

# Check if key exists
print("name" in student)       # True
print("email" in student)      # False
print("email" not in student)  # True

# Check if value exists
print(25 in student.values())  # True
```

---

## Nested Dictionaries

Dictionaries inside dictionaries.

```python
students = {
    "alice": {
        "age": 25,
        "grade": "A",
        "courses": ["Math", "Science"]
    },
    "bob": {
        "age": 22,
        "grade": "B",
        "courses": ["English", "History"]
    }
}

# Access nested values
print(students["alice"]["age"])          # 25
print(students["alice"]["courses"][0])   # Math
print(students["bob"]["grade"])          # B

# Loop through nested dict
for name, info in students.items():
    print(f"\n{name.title()}:")
    for key, value in info.items():
        print(f"  {key}: {value}")
```

```mermaid
graph TD
    A[students] --> B["'alice'"]
    A --> C["'bob'"]
    B --> B1["age: 25"]
    B --> B2["grade: 'A'"]
    B --> B3["courses: ['Math', 'Science']"]
    C --> C1["age: 22"]
    C --> C2["grade: 'B'"]
    C --> C3["courses: ['English', 'History']"]
```

---

## Dictionary Comprehension

Create dictionaries in a single line.

```python
# Squares of numbers
squares = {x: x**2 for x in range(1, 6)}
print(squares)  # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

# From two lists
keys = ["name", "age", "city"]
values = ["Alice", 25, "Mumbai"]
person = {k: v for k, v in zip(keys, values)}
print(person)  # {'name': 'Alice', 'age': 25, 'city': 'Mumbai'}

# Filter items
scores = {"Alice": 90, "Bob": 55, "Charlie": 78, "Diana": 42}
passed = {name: score for name, score in scores.items() if score >= 60}
print(passed)  # {'Alice': 90, 'Charlie': 78}

# Swap keys and values
original = {"a": 1, "b": 2, "c": 3}
swapped = {v: k for k, v in original.items()}
print(swapped)  # {1: 'a', 2: 'b', 3: 'c'}
```

---

## Merging Dictionaries

```python
dict1 = {"a": 1, "b": 2}
dict2 = {"c": 3, "d": 4}

# Method 1: update()
merged = dict1.copy()
merged.update(dict2)
print(merged)  # {'a': 1, 'b': 2, 'c': 3, 'd': 4}

# Method 2: ** unpacking
merged = {**dict1, **dict2}
print(merged)  # {'a': 1, 'b': 2, 'c': 3, 'd': 4}

# Method 3: | operator (Python 3.9+)
merged = dict1 | dict2
print(merged)  # {'a': 1, 'b': 2, 'c': 3, 'd': 4}
```

---

## Practical Examples

### Word Counter

```python
text = "the cat sat on the mat the cat"
words = text.split()

word_count = {}
for word in words:
    word_count[word] = word_count.get(word, 0) + 1

print(word_count)
# {'the': 3, 'cat': 2, 'sat': 1, 'on': 1, 'mat': 1}
```

### Student Grades

```python
grades = {
    "Alice": [90, 85, 92],
    "Bob": [78, 82, 88],
    "Charlie": [95, 90, 98]
}

for student, scores in grades.items():
    avg = sum(scores) / len(scores)
    print(f"{student}: Average = {avg:.1f}")
```

### Phonebook

```python
phonebook = {}

# Add contacts
phonebook["Alice"] = "123-456-7890"
phonebook["Bob"] = "098-765-4321"

# Look up a contact
name = "Alice"
if name in phonebook:
    print(f"{name}: {phonebook[name]}")
else:
    print(f"{name} not found")
```

---

## Summary

| Operation          | Example                                | Description                   |
|--------------------|----------------------------------------|-------------------------------|
| Create             | `{"a": 1, "b": 2}`                    | Key-value pairs               |
| Access             | `d["key"]` or `d.get("key")`          | Get value by key              |
| Add / Update       | `d["key"] = value`                     | Set key-value pair            |
| Remove             | `d.pop("key")`                         | Remove by key                 |
| Keys               | `d.keys()`                             | All keys                      |
| Values             | `d.values()`                           | All values                    |
| Items              | `d.items()`                            | Key-value tuples              |
| Check key          | `"key" in d`                           | Check existence               |
| Loop               | `for k, v in d.items():`              | Iterate                       |
| Comprehension      | `{k: v for k, v in ...}`              | Create from expression        |
| Merge              | `d1 \| d2` or `{**d1, **d2}`          | Combine dicts                 |

---

**Previous:** [← 10 - Sets](10_Sets.md)
**Next:** [12 - Functions →](12_Functions.md)
