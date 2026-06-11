# 10 - Sets

## What is a Set?

A **set** is an **unordered** collection of **unique** items. Sets automatically remove duplicates and do not support indexing.

```python
fruits = {"apple", "banana", "cherry"}
numbers = {1, 2, 3, 4, 5}
```

### Key Properties

```mermaid
graph LR
    A[Python Set] --> B["Unordered\n(no index)"]
    A --> C["No Duplicates\n(unique items only)"]
    A --> D["Mutable\n(can add/remove)"]
    A --> E["Cannot contain\nmutable items\n(no lists/dicts)"]
```

---

## Creating Sets

```python
# Using curly braces
colors = {"red", "green", "blue"}

# Duplicates are automatically removed
nums = {1, 2, 2, 3, 3, 3}
print(nums)  # {1, 2, 3}

# Empty set — must use set(), NOT {}
empty_set = set()     # ✅ empty set
empty_dict = {}       # ❌ this creates an empty dictionary!

# From a list (removes duplicates)
my_list = [1, 2, 2, 3, 3, 4]
my_set = set(my_list)
print(my_set)  # {1, 2, 3, 4}

# From a string
char_set = set("hello")
print(char_set)  # {'h', 'e', 'l', 'o'} — order may vary
```

---

## Sets are Unordered

```python
colors = {"red", "green", "blue"}

# ❌ Cannot access by index
# print(colors[0])  # TypeError!

# ❌ Cannot slice
# print(colors[0:2])  # TypeError!

# ✅ Can check membership
print("red" in colors)  # True

# ✅ Can loop through
for color in colors:
    print(color)
```

---

## Adding and Removing Elements

### Adding

```python
fruits = {"apple", "banana"}

# Add single item
fruits.add("cherry")
print(fruits)  # {'apple', 'banana', 'cherry'}

# Add multiple items
fruits.update(["date", "elderberry"])
print(fruits)  # {'apple', 'banana', 'cherry', 'date', 'elderberry'}

# Adding duplicates has no effect
fruits.add("apple")
print(fruits)  # same — 'apple' already exists
```

### Removing

```python
fruits = {"apple", "banana", "cherry", "date"}

# remove() — raises error if not found
fruits.remove("banana")
print(fruits)  # {'apple', 'cherry', 'date'}
# fruits.remove("grape")  # ❌ KeyError!

# discard() — does NOT raise error if not found
fruits.discard("grape")  # ✅ no error
fruits.discard("cherry")
print(fruits)  # {'apple', 'date'}

# pop() — removes and returns a random item
item = fruits.pop()
print(f"Removed: {item}")

# clear() — remove all items
fruits.clear()
print(fruits)  # set()
```

---

## Set Operations (Math)

This is where sets really shine! Set operations work just like in mathematics.

```mermaid
graph TD
    subgraph "A = {1, 2, 3, 4}"
        A1[1] 
        A2[2]
        A3[3]
        A4[4]
    end
    subgraph "B = {3, 4, 5, 6}"
        B1[3]
        B2[4]
        B3[5]
        B4[6]
    end
```

### Union (`|`) — All items from both sets

```python
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

print(A | B)           # {1, 2, 3, 4, 5, 6}
print(A.union(B))      # {1, 2, 3, 4, 5, 6}
```

### Intersection (`&`) — Items in both sets

```python
print(A & B)               # {3, 4}
print(A.intersection(B))   # {3, 4}
```

### Difference (`-`) — Items in A but not in B

```python
print(A - B)               # {1, 2}
print(A.difference(B))     # {1, 2}

print(B - A)               # {5, 6}
```

### Symmetric Difference (`^`) — Items in either set but not both

```python
print(A ^ B)                       # {1, 2, 5, 6}
print(A.symmetric_difference(B))   # {1, 2, 5, 6}
```

### Visual Summary

```mermaid
flowchart LR
    subgraph "A | B (Union)"
        U["{1, 2, 3, 4, 5, 6}"]
    end
    subgraph "A & B (Intersection)"
        I["{3, 4}"]
    end
    subgraph "A - B (Difference)"
        D["{1, 2}"]
    end
    subgraph "A ^ B (Symmetric Diff)"
        S["{1, 2, 5, 6}"]
    end
```

---

## Subset, Superset, Disjoint

```python
A = {1, 2, 3}
B = {1, 2, 3, 4, 5}
C = {6, 7, 8}

# Subset — is A contained in B?
print(A.issubset(B))     # True
print(A <= B)             # True

# Superset — does B contain A?
print(B.issuperset(A))   # True
print(B >= A)             # True

# Disjoint — no common elements?
print(A.isdisjoint(C))   # True (no overlap)
print(A.isdisjoint(B))   # False (they share elements)
```

---

## Frozen Sets

A **frozenset** is an **immutable** set — you can't add or remove items after creation.

```python
fs = frozenset([1, 2, 3, 4])
print(fs)  # frozenset({1, 2, 3, 4})

# ❌ Cannot modify
# fs.add(5)     # AttributeError!
# fs.remove(1)  # AttributeError!

# ✅ Can use set operations
fs2 = frozenset([3, 4, 5, 6])
print(fs | fs2)   # frozenset({1, 2, 3, 4, 5, 6})
print(fs & fs2)   # frozenset({3, 4})

# ✅ Can be used as dictionary keys (unlike regular sets)
locations = {
    frozenset({"lat", "lon"}): "GPS",
    frozenset({"x", "y", "z"}): "3D"
}
```

---

## Practical Examples

### Remove Duplicates from a List

```python
my_list = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4]
unique = list(set(my_list))
print(unique)  # [1, 2, 3, 4]
```

### Find Common Elements

```python
list1 = [1, 2, 3, 4, 5]
list2 = [4, 5, 6, 7, 8]

common = set(list1) & set(list2)
print(common)  # {4, 5}
```

### Find Unique Characters in a String

```python
text = "hello world"
unique_chars = set(text)
print(unique_chars)
# {'h', 'e', 'l', 'o', ' ', 'w', 'r', 'd'}
```

### Membership Testing (Sets are Faster!)

```python
# Sets are much faster than lists for 'in' checks
valid_users = {"alice", "bob", "charlie", "diana"}

username = "bob"
if username in valid_users:
    print("Access granted")
```

---

## Set Comprehension

```python
# Create a set using comprehension
squares = {x**2 for x in range(1, 6)}
print(squares)  # {1, 4, 9, 16, 25}

# Filter with condition
evens = {x for x in range(20) if x % 2 == 0}
print(evens)  # {0, 2, 4, 6, 8, 10, 12, 14, 16, 18}
```

---

## Summary

| Operation            | Method / Operator     | Description                        |
|----------------------|-----------------------|------------------------------------|
| Create               | `{1, 2, 3}`          | Set with values                    |
| Empty set            | `set()`               | Not `{}` (that's a dict!)         |
| Add                  | `s.add(x)`            | Add single item                    |
| Update               | `s.update([1,2])`     | Add multiple items                 |
| Remove               | `s.remove(x)`         | Remove (error if missing)          |
| Discard              | `s.discard(x)`        | Remove (no error if missing)       |
| Union                | `A \| B`              | All items from both                |
| Intersection         | `A & B`               | Common items                       |
| Difference           | `A - B`               | Items in A, not in B               |
| Symmetric Difference | `A ^ B`               | Items in either, not both          |
| Subset               | `A <= B`              | Is A inside B?                     |
| Superset             | `A >= B`              | Does A contain B?                  |
| Frozenset            | `frozenset([1,2,3])`  | Immutable set                      |

---

**Previous:** [← 09 - Tuples](09_Tuples.md)
**Next:** [11 - Dictionaries →](11_Dictionaries.md)
