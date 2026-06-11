# 03 - Operators

## What are Operators?

Operators are special symbols that perform operations on values (called **operands**).

```python
result = 10 + 5  # '+' is the operator, 10 and 5 are operands
```

---

## Types of Operators

```mermaid
graph TD
    A[Python Operators] --> B[Arithmetic]
    A --> C[Comparison]
    A --> D[Logical]
    A --> E[Assignment]
    A --> F[Bitwise]
    A --> G[Membership]
    A --> H[Identity]
```

---

## 1. Arithmetic Operators

Used for basic math operations.

| Operator | Name            | Example    | Result |
|----------|-----------------|------------|--------|
| `+`      | Addition        | `10 + 3`   | `13`   |
| `-`      | Subtraction     | `10 - 3`   | `7`    |
| `*`      | Multiplication  | `10 * 3`   | `30`   |
| `/`      | Division        | `10 / 3`   | `3.33` |
| `//`     | Floor Division  | `10 // 3`  | `3`    |
| `%`      | Modulus         | `10 % 3`   | `1`    |
| `**`     | Exponentiation  | `2 ** 3`   | `8`    |

```python
a = 10
b = 3

print(a + b)   # 13  → Addition
print(a - b)   # 7   → Subtraction
print(a * b)   # 30  → Multiplication
print(a / b)   # 3.3333  → Division (always returns float)
print(a // b)  # 3   → Floor Division (removes decimal)
print(a % b)   # 1   → Modulus (remainder)
print(a ** b)  # 1000 → Power (10³)
```

### Division vs Floor Division

```mermaid
flowchart LR
    A["10 / 3 = 3.333..."] -->|"Regular Division\n(always float)"| B["3.3333"]
    C["10 // 3 = 3"] -->|"Floor Division\n(rounds down)"| D["3"]
    E["-10 // 3 = -4"] -->|"Floors toward\nnegative infinity"| F["-4"]
```

```python
print(10 / 3)    # 3.3333 (float division)
print(10 // 3)   # 3      (floor division)
print(-10 // 3)  # -4     (floors toward negative infinity, NOT -3)
```

---

## 2. Comparison (Relational) Operators

Compare two values and return `True` or `False`.

| Operator | Meaning                  | Example   | Result  |
|----------|--------------------------|-----------|---------|
| `==`     | Equal to                 | `5 == 5`  | `True`  |
| `!=`     | Not equal to             | `5 != 3`  | `True`  |
| `>`      | Greater than             | `5 > 3`   | `True`  |
| `<`      | Less than                | `5 < 3`   | `False` |
| `>=`     | Greater than or equal to | `5 >= 5`  | `True`  |
| `<=`     | Less than or equal to    | `3 <= 5`  | `True`  |

```python
x = 10
y = 20

print(x == y)   # False
print(x != y)   # True
print(x > y)    # False
print(x < y)    # True
print(x >= 10)  # True
print(x <= 5)   # False
```

### Chained Comparisons (Python Special!)

```python
age = 25
# Instead of: age >= 18 and age <= 65
print(18 <= age <= 65)  # True — Python allows chaining!

x = 5
print(1 < x < 10)   # True
print(1 < x > 10)   # False
```

---

## 3. Logical Operators

Combine multiple conditions.

| Operator | Meaning                          | Example              | Result  |
|----------|----------------------------------|----------------------|---------|
| `and`    | True if **both** are True        | `True and False`     | `False` |
| `or`     | True if **at least one** is True | `True or False`      | `True`  |
| `not`    | Reverses the result              | `not True`           | `False` |

```python
age = 25
has_id = True

# and — both must be True
print(age >= 18 and has_id)   # True

# or — at least one must be True
print(age >= 18 or has_id)    # True

# not — reverses True/False
print(not has_id)             # False
```

### Truth Table

```mermaid
graph TD
    subgraph "AND"
        A1["True AND True = True"]
        A2["True AND False = False"]
        A3["False AND True = False"]
        A4["False AND False = False"]
    end
    subgraph "OR"
        B1["True OR True = True"]
        B2["True OR False = True"]
        B3["False OR True = True"]
        B4["False OR False = False"]
    end
    subgraph "NOT"
        C1["NOT True = False"]
        C2["NOT False = True"]
    end
```

### Short-Circuit Evaluation

Python stops evaluating as soon as the result is known:

```python
# 'and' stops at the first False
print(False and print("This won't run"))  # False — second part skipped

# 'or' stops at the first True
print(True or print("This won't run"))    # True — second part skipped
```

---

## 4. Assignment Operators

Assign and update values.

| Operator | Example    | Same As       |
|----------|------------|---------------|
| `=`      | `x = 5`    | `x = 5`       |
| `+=`     | `x += 3`   | `x = x + 3`   |
| `-=`     | `x -= 3`   | `x = x - 3`   |
| `*=`     | `x *= 3`   | `x = x * 3`   |
| `/=`     | `x /= 3`   | `x = x / 3`   |
| `//=`    | `x //= 3`  | `x = x // 3`  |
| `%=`     | `x %= 3`   | `x = x % 3`   |
| `**=`    | `x **= 3`  | `x = x ** 3`  |

```python
x = 10

x += 5   # x = 10 + 5 = 15
print(x) # 15

x -= 3   # x = 15 - 3 = 12
print(x) # 12

x *= 2   # x = 12 * 2 = 24
print(x) # 24

x //= 5  # x = 24 // 5 = 4
print(x) # 4
```

> **Note:** Python does NOT have `++` or `--` operators (unlike C/C++).

---

## 5. Membership Operators

Check if a value exists **in** a sequence (string, list, tuple, etc.).

| Operator  | Meaning              | Example                | Result  |
|-----------|----------------------|------------------------|---------|
| `in`      | Is present in        | `"a" in "cat"`         | `True`  |
| `not in`  | Is NOT present in    | `"x" not in "cat"`     | `True`  |

```python
# In a string
print("p" in "python")       # True
print("z" in "python")       # False

# In a list
fruits = ["apple", "banana", "cherry"]
print("banana" in fruits)     # True
print("grape" not in fruits)  # True

# In a dictionary (checks keys, not values)
student = {"name": "Alice", "age": 25}
print("name" in student)      # True
print("Alice" in student)     # False (it's a value, not a key)
```

---

## 6. Identity Operators

Check if two variables refer to the **same object in memory** (not just equal values).

| Operator  | Meaning                   | Example          |
|-----------|---------------------------|------------------|
| `is`      | Same object in memory     | `x is y`         |
| `is not`  | Different objects          | `x is not y`     |

```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

# == checks if values are equal
print(a == b)    # True (same values)

# 'is' checks if they are the SAME object in memory
print(a is b)    # False (different objects)
print(a is c)    # True (c points to same object as a)

# Check with id()
print(id(a))     # e.g., 140234567890
print(id(b))     # different number
print(id(c))     # same as id(a)
```

```mermaid
flowchart TD
    subgraph Memory
        OBJ1["[1, 2, 3]"]
        OBJ2["[1, 2, 3]"]
    end
    A["a"] --> OBJ1
    C["c"] --> OBJ1
    B["b"] --> OBJ2
    
    R1["a == b → True\n(same values)"]
    R2["a is b → False\n(different objects)"]
    R3["a is c → True\n(same object)"]
```

### When to Use `is` vs `==`

```python
# Use 'is' for None, True, False
x = None
print(x is None)     # ✅ Correct
print(x == None)     # ⚠️ Works but not recommended

# Use '==' for value comparison
print(5 == 5.0)      # True (same value)
print(5 is 5.0)      # False (different types/objects)
```

---

## 7. Bitwise Operators

Operate on numbers at the **binary (bit) level**. Useful for low-level programming.

| Operator | Name       | Example    | Result  | Explanation         |
|----------|------------|------------|---------|---------------------|
| `&`      | AND        | `5 & 3`    | `1`     | `0101 & 0011 = 0001`|
| `\|`     | OR         | `5 \| 3`   | `7`     | `0101 \| 0011 = 0111`|
| `^`      | XOR        | `5 ^ 3`    | `6`     | `0101 ^ 0011 = 0110`|
| `~`      | NOT        | `~5`       | `-6`    | Flips all bits       |
| `<<`     | Left Shift | `5 << 1`   | `10`    | `0101 → 1010`       |
| `>>`     | Right Shift| `5 >> 1`   | `2`     | `0101 → 0010`       |

```python
a = 5  # binary: 0101
b = 3  # binary: 0011

print(a & b)   # 1   → AND:  0101 & 0011 = 0001
print(a | b)   # 7   → OR:   0101 | 0011 = 0111
print(a ^ b)   # 6   → XOR:  0101 ^ 0011 = 0110
print(~a)      # -6  → NOT:  flips bits
print(a << 1)  # 10  → Left shift: 0101 → 1010
print(a >> 1)  # 2   → Right shift: 0101 → 0010
```

---

## Operator Precedence

When multiple operators are in one expression, Python follows this order (highest to lowest):

| Priority | Operator                   | Description          |
|----------|----------------------------|----------------------|
| 1 (High) | `**`                       | Exponentiation       |
| 2        | `~`, `+x`, `-x`           | Unary operators      |
| 3        | `*`, `/`, `//`, `%`       | Multiply/Divide      |
| 4        | `+`, `-`                   | Add/Subtract         |
| 5        | `<<`, `>>`                 | Bitwise shifts       |
| 6        | `&`                        | Bitwise AND          |
| 7        | `^`                        | Bitwise XOR          |
| 8        | `\|`                       | Bitwise OR           |
| 9        | `==`, `!=`, `<`, `>`, etc. | Comparisons          |
| 10       | `not`                      | Logical NOT          |
| 11       | `and`                      | Logical AND          |
| 12 (Low) | `or`                       | Logical OR           |

```python
# Example: What does this evaluate to?
result = 2 + 3 * 4 ** 2
# Step 1: 4 ** 2 = 16
# Step 2: 3 * 16 = 48
# Step 3: 2 + 48 = 50
print(result)  # 50

# Use parentheses to make it clear
result = (2 + 3) * (4 ** 2)  # 5 * 16 = 80
print(result)  # 80
```

> **Tip:** When in doubt, use **parentheses `()`** to make the order clear!

---

## Summary

| Operator Type  | Operators                           | Purpose                     |
|----------------|-------------------------------------|-----------------------------|
| Arithmetic     | `+`, `-`, `*`, `/`, `//`, `%`, `**` | Math operations             |
| Comparison     | `==`, `!=`, `>`, `<`, `>=`, `<=`    | Compare values              |
| Logical        | `and`, `or`, `not`                  | Combine conditions          |
| Assignment     | `=`, `+=`, `-=`, `*=`, etc.         | Assign/update values        |
| Membership     | `in`, `not in`                      | Check existence in sequence |
| Identity       | `is`, `is not`                      | Check same object           |
| Bitwise        | `&`, `\|`, `^`, `~`, `<<`, `>>`    | Binary-level operations     |

---

**Previous:** [← 02 - Variables and Data Types](02_Variables_and_Data_Types.md)
**Next:** [04 - Strings →](04_Strings.md)
