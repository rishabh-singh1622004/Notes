# 12 - Functions

## What is a Function?

A **function** is a reusable block of code that performs a specific task. Instead of writing the same code again and again, you define it once and call it whenever needed.

```mermaid
flowchart LR
    A["Input\n(arguments)"] --> B["Function\n(process)"]
    B --> C["Output\n(return value)"]
```

### Why Use Functions?

- **Reusability** — Write once, use many times
- **Organization** — Break large programs into smaller pieces
- **Readability** — Makes code easier to understand
- **Testing** — Easier to test individual pieces

---

## Defining and Calling Functions

```python
# Define a function
def greet():
    print("Hello, World!")

# Call (use) the function
greet()   # Hello, World!
greet()   # Hello, World!
```

> **Note:** The function body must be **indented**. The function doesn't run until you **call** it.

---

## Parameters and Arguments

**Parameters** = variables in the function definition
**Arguments** = actual values you pass when calling

```python
def greet(name):           # 'name' is a parameter
    print(f"Hello, {name}!")

greet("Alice")              # "Alice" is an argument
greet("Bob")                # "Bob" is an argument
```

### Multiple Parameters

```python
def add(a, b):
    result = a + b
    print(f"{a} + {b} = {result}")

add(3, 5)    # 3 + 5 = 8
add(10, 20)  # 10 + 20 = 30
```

---

## Return Values

Use `return` to send a value back from a function.

```python
def add(a, b):
    return a + b

result = add(3, 5)
print(result)  # 8

# Use directly in expressions
print(add(10, 20) * 2)  # 60
```

### Returning Multiple Values

```python
def get_min_max(numbers):
    return min(numbers), max(numbers)

lowest, highest = get_min_max([3, 1, 7, 2, 9])
print(f"Min: {lowest}, Max: {highest}")  # Min: 1, Max: 9
```

### Return vs Print

```python
# return — sends value back, can be stored/used
def add_return(a, b):
    return a + b

result = add_return(3, 5)   # result = 8

# print — just displays, returns None
def add_print(a, b):
    print(a + b)

result = add_print(3, 5)    # prints 8, but result = None
```

---

## Types of Arguments

### 1. Positional Arguments

Arguments are matched by position (order matters).

```python
def describe(name, age, city):
    print(f"{name}, {age} years old, from {city}")

describe("Alice", 25, "Mumbai")    # ✅ Correct order
# describe(25, "Alice", "Mumbai")  # ⚠️ Wrong — name gets 25!
```

### 2. Keyword Arguments

Arguments are passed by name (order doesn't matter).

```python
def describe(name, age, city):
    print(f"{name}, {age} years old, from {city}")

describe(city="Mumbai", name="Alice", age=25)  # ✅ Any order!
describe("Alice", city="Mumbai", age=25)        # ✅ Mix positional + keyword
# describe(name="Alice", 25, "Mumbai")          # ❌ Positional after keyword!
```

### 3. Default Arguments

Give parameters default values.

```python
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}!")

greet("Alice")              # Hello, Alice!
greet("Bob", "Good morning") # Good morning, Bob!
```

> Default parameters must come **after** non-default parameters.

### 4. `*args` — Variable Number of Arguments

Accept any number of positional arguments (collected as a **tuple**).

```python
def add_all(*numbers):
    total = sum(numbers)
    print(f"Sum: {total}")

add_all(1, 2)           # Sum: 3
add_all(1, 2, 3, 4, 5)  # Sum: 15
add_all(10)              # Sum: 10
```

### 5. `**kwargs` — Variable Keyword Arguments

Accept any number of keyword arguments (collected as a **dictionary**).

```python
def print_info(**details):
    for key, value in details.items():
        print(f"{key}: {value}")

print_info(name="Alice", age=25, city="Mumbai")
# name: Alice
# age: 25
# city: Mumbai
```

### Combining All Types

```python
def func(a, b, *args, **kwargs):
    print(f"a = {a}")
    print(f"b = {b}")
    print(f"args = {args}")
    print(f"kwargs = {kwargs}")

func(1, 2, 3, 4, 5, x=10, y=20)
# a = 1
# b = 2
# args = (3, 4, 5)
# kwargs = {'x': 10, 'y': 20}
```

```mermaid
flowchart TD
    A["Function Parameters"] --> B["Positional\nfunc(a, b)"]
    A --> C["Default\nfunc(a, b=10)"]
    A --> D["*args\nfunc(*args)"]
    A --> E["**kwargs\nfunc(**kwargs)"]
    B --> F["Order matters"]
    C --> F2["Optional with default"]
    D --> F3["Tuple of extra args"]
    E --> F4["Dict of extra kwargs"]
```

---

## Variable Scope

**Scope** determines where a variable can be accessed.

### Local vs Global

```python
x = 10  # Global variable

def my_func():
    y = 5   # Local variable (only inside this function)
    print(x)  # ✅ Can read global
    print(y)  # ✅ Can read local

my_func()
print(x)  # ✅ 10
# print(y)  # ❌ NameError — y is local to my_func
```

### The `global` Keyword

```python
count = 0

def increment():
    global count     # allows modifying the global variable
    count += 1

increment()
increment()
print(count)  # 2
```

> **Avoid using `global`** when possible — it makes code harder to understand. Prefer returning values instead.

```mermaid
flowchart TD
    subgraph Global Scope
        A["x = 10"]
        subgraph "my_func() — Local Scope"
            B["y = 5"]
            C["Can access x ✅"]
            D["Can access y ✅"]
        end
        E["Can access x ✅"]
        F["Cannot access y ❌"]
    end
```

---

## Lambda Functions (Anonymous Functions)

Small, one-line functions without a name.

```python
# Syntax: lambda parameters: expression

# Regular function
def square(x):
    return x ** 2

# Same thing as lambda
square = lambda x: x ** 2
print(square(5))  # 25

# Lambda with multiple parameters
add = lambda a, b: a + b
print(add(3, 5))  # 8

# Lambda with conditional
check = lambda x: "Even" if x % 2 == 0 else "Odd"
print(check(4))  # Even
print(check(7))  # Odd
```

### Lambda with Built-in Functions

```python
# sort by custom key
students = [("Alice", 90), ("Bob", 75), ("Charlie", 88)]
students.sort(key=lambda s: s[1])
print(students)  # [('Bob', 75), ('Charlie', 88), ('Alice', 90)]

# filter — keep items that satisfy a condition
numbers = [1, 2, 3, 4, 5, 6, 7, 8]
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4, 6, 8]

# map — apply function to each item
squares = list(map(lambda x: x**2, [1, 2, 3, 4, 5]))
print(squares)  # [1, 4, 9, 16, 25]
```

---

## `map()`, `filter()`, `reduce()`

### `map()` — Apply a function to every item

```python
numbers = [1, 2, 3, 4, 5]

# Square each number
squared = list(map(lambda x: x**2, numbers))
print(squared)  # [1, 4, 9, 16, 25]

# Convert strings to integers
str_nums = ["1", "2", "3"]
int_nums = list(map(int, str_nums))
print(int_nums)  # [1, 2, 3]
```

### `filter()` — Keep items that match a condition

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Keep even numbers only
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4, 6, 8, 10]
```

### `reduce()` — Reduce to a single value

```python
from functools import reduce

numbers = [1, 2, 3, 4, 5]

# Sum all numbers
total = reduce(lambda a, b: a + b, numbers)
print(total)  # 15

# Find maximum
maximum = reduce(lambda a, b: a if a > b else b, numbers)
print(maximum)  # 5
```

---

## Docstrings

A string at the beginning of a function that documents what it does.

```python
def calculate_area(length, width):
    """
    Calculate the area of a rectangle.
    
    Parameters:
        length (float): The length of the rectangle
        width (float): The width of the rectangle
    
    Returns:
        float: The area of the rectangle
    """
    return length * width

# View the docstring
help(calculate_area)
print(calculate_area.__doc__)
```

---

## Recursive Functions

A function that **calls itself**.

```python
# Factorial: 5! = 5 × 4 × 3 × 2 × 1 = 120
def factorial(n):
    if n == 0 or n == 1:   # Base case
        return 1
    return n * factorial(n - 1)  # Recursive case

print(factorial(5))  # 120
```

```mermaid
flowchart TD
    A["factorial(5)"] --> B["5 × factorial(4)"]
    B --> C["4 × factorial(3)"]
    C --> D["3 × factorial(2)"]
    D --> E["2 × factorial(1)"]
    E --> F["return 1 (base case)"]
    F --> G["2 × 1 = 2"]
    G --> H["3 × 2 = 6"]
    H --> I["4 × 6 = 24"]
    I --> J["5 × 24 = 120"]
```

### Fibonacci (Recursive)

```python
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

for i in range(10):
    print(fibonacci(i), end=" ")
# 0 1 1 2 3 5 8 13 21 34
```

> **Warning:** Recursion can be slow for large inputs. Use loops or memoization for better performance.

---

## Practical Examples

### Example 1: Temperature Converter

```python
def celsius_to_fahrenheit(c):
    return (c * 9/5) + 32

def fahrenheit_to_celsius(f):
    return (f - 32) * 5/9

print(celsius_to_fahrenheit(100))   # 212.0
print(fahrenheit_to_celsius(72))    # 22.22
```

### Example 2: Password Validator

```python
def is_valid_password(password):
    if len(password) < 8:
        return False, "Too short (min 8 chars)"
    if not any(c.isupper() for c in password):
        return False, "Must have uppercase letter"
    if not any(c.isdigit() for c in password):
        return False, "Must have a digit"
    return True, "Valid password"

valid, message = is_valid_password("Hello123")
print(f"{valid}: {message}")  # True: Valid password
```

---

## Summary

| Concept          | Example                                | Description                     |
|------------------|----------------------------------------|---------------------------------|
| Define           | `def func():`                          | Create a function               |
| Call             | `func()`                               | Execute the function            |
| Parameters       | `def func(a, b):`                      | Input variables                 |
| Return           | `return value`                         | Send value back                 |
| Default args     | `def func(a, b=10):`                   | Optional with default           |
| `*args`          | `def func(*args):`                     | Variable positional args        |
| `**kwargs`       | `def func(**kwargs):`                  | Variable keyword args           |
| Lambda           | `lambda x: x**2`                       | One-line anonymous function     |
| `map()`          | `map(func, iterable)`                  | Apply to each item              |
| `filter()`       | `filter(func, iterable)`              | Keep matching items             |
| Scope            | Local vs Global                        | Where variables are accessible  |
| Recursion        | Function calls itself                  | Self-referencing function       |

---

**Previous:** [← 11 - Dictionaries](11_Dictionaries.md)
**Next:** [13 - Modules and Packages →](13_Modules_and_Packages.md)
