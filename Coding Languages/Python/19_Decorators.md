# 19 - Decorators

## What is a Decorator?

A **decorator** is a function that takes another function and **extends or modifies its behavior** without changing its code. Think of it as wrapping a gift — the gift (function) stays the same, but you add a wrapper (decorator) around it.

```mermaid
flowchart LR
    A["Original Function"] --> B["Decorator\n(wraps it)"]
    B --> C["Enhanced Function\n(same function + extra behavior)"]
```

---

## Functions are Objects

Before understanding decorators, remember: in Python, functions are **objects** that can be passed around.

```python
def greet(name):
    return f"Hello, {name}!"

# Assign function to a variable
say_hello = greet
print(say_hello("Alice"))  # Hello, Alice!

# Pass function as an argument
def call_func(func, name):
    return func(name)

print(call_func(greet, "Bob"))  # Hello, Bob!

# Return function from function
def get_greeter():
    def hello(name):
        return f"Hi, {name}!"
    return hello

greeter = get_greeter()
print(greeter("Charlie"))  # Hi, Charlie!
```

---

## Your First Decorator

```python
def my_decorator(func):
    def wrapper():
        print("Something before the function")
        func()
        print("Something after the function")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")

say_hello()
```

Output:
```
Something before the function
Hello!
Something after the function
```

### Without `@` Syntax (Same Thing)

```python
def say_hello():
    print("Hello!")

say_hello = my_decorator(say_hello)  # This is what @ does!
say_hello()
```

```mermaid
flowchart TD
    A["@my_decorator"] --> B["my_decorator(say_hello)"]
    B --> C["Returns wrapper()"]
    C --> D["say_hello now = wrapper()"]
    D --> E["Calling say_hello()\nactually calls wrapper()"]
```

---

## Decorators with Arguments

To handle functions that take arguments, use `*args` and `**kwargs`.

```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}...")
        result = func(*args, **kwargs)
        print(f"Done!")
        return result
    return wrapper

@my_decorator
def add(a, b):
    return a + b

@my_decorator
def greet(name):
    return f"Hello, {name}!"

print(add(3, 5))
# Calling add...
# Done!
# 8

print(greet("Alice"))
# Calling greet...
# Done!
# Hello, Alice!
```

---

## Practical Decorator Examples

### 1. Timer Decorator

Measure how long a function takes to run.

```python
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)
    print("Done sleeping!")

slow_function()
# Done sleeping!
# slow_function took 1.0012 seconds
```

### 2. Logger Decorator

Log every function call.

```python
def logger(func):
    def wrapper(*args, **kwargs):
        print(f"📝 Calling: {func.__name__}(args={args}, kwargs={kwargs})")
        result = func(*args, **kwargs)
        print(f"📝 Returned: {result}")
        return result
    return wrapper

@logger
def multiply(a, b):
    return a * b

multiply(3, 5)
# 📝 Calling: multiply(args=(3, 5), kwargs={})
# 📝 Returned: 15
```

### 3. Retry Decorator

Retry a function if it fails.

```python
import random

def retry(max_attempts=3):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    print(f"Attempt {attempt} failed: {e}")
                    if attempt == max_attempts:
                        raise
        return wrapper
    return decorator

@retry(max_attempts=3)
def unreliable_function():
    if random.random() < 0.7:
        raise ConnectionError("Connection failed!")
    return "Success!"

result = unreliable_function()
print(result)
```

### 4. Cache (Memoize) Decorator

Remember results to avoid recalculating.

```python
def memoize(func):
    cache = {}
    def wrapper(*args):
        if args in cache:
            print(f"  (cached result for {args})")
            return cache[args]
        result = func(*args)
        cache[args] = result
        return result
    return wrapper

@memoize
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(10))  # 55 — much faster with caching!
```

> Python has a built-in version: `@functools.lru_cache`

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(100))  # Instant!
```

---

## Preserving Function Metadata

Decorators replace the original function, which loses its name and docstring. Use `@functools.wraps` to fix this.

```python
from functools import wraps

def my_decorator(func):
    @wraps(func)  # preserves original function's metadata
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper

@my_decorator
def greet(name):
    """Greet a person by name."""
    return f"Hello, {name}!"

print(greet.__name__)  # greet (not 'wrapper')
print(greet.__doc__)   # Greet a person by name.
```

---

## Decorators with Parameters

When you need to pass arguments to the decorator itself.

```python
from functools import wraps

def repeat(times):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(times=3)
def say_hello(name):
    print(f"Hello, {name}!")

say_hello("Alice")
# Hello, Alice!
# Hello, Alice!
# Hello, Alice!
```

```mermaid
flowchart TD
    A["@repeat(times=3)"] --> B["repeat(3) returns decorator"]
    B --> C["decorator(say_hello) returns wrapper"]
    C --> D["say_hello = wrapper"]
    D --> E["Calling say_hello()\nruns func() 3 times"]
```

---

## Class-Based Decorators

You can also use classes as decorators.

```python
class CountCalls:
    def __init__(self, func):
        self.func = func
        self.count = 0
    
    def __call__(self, *args, **kwargs):
        self.count += 1
        print(f"Call #{self.count} to {self.func.__name__}")
        return self.func(*args, **kwargs)

@CountCalls
def say_hello(name):
    print(f"Hello, {name}!")

say_hello("Alice")  # Call #1 to say_hello → Hello, Alice!
say_hello("Bob")    # Call #2 to say_hello → Hello, Bob!
say_hello("Charlie")# Call #3 to say_hello → Hello, Charlie!
```

---

## Stacking Multiple Decorators

You can apply multiple decorators to one function. They are applied bottom-up.

```python
def bold(func):
    def wrapper(*args, **kwargs):
        return f"<b>{func(*args, **kwargs)}</b>"
    return wrapper

def italic(func):
    def wrapper(*args, **kwargs):
        return f"<i>{func(*args, **kwargs)}</i>"
    return wrapper

@bold
@italic
def greet(name):
    return f"Hello, {name}"

print(greet("Alice"))  # <b><i>Hello, Alice</i></b>
```

```mermaid
flowchart TD
    A["@bold"] --> B["@italic"]
    B --> C["greet()"]
    C -->|"returns"| D["'Hello, Alice'"]
    D -->|"italic wraps"| E["'<i>Hello, Alice</i>'"]
    E -->|"bold wraps"| F["'<b><i>Hello, Alice</i></b>'"]
```

---

## Built-in Decorators

| Decorator          | Purpose                              |
|--------------------|--------------------------------------|
| `@property`        | Make method act like an attribute    |
| `@staticmethod`    | No access to class or instance       |
| `@classmethod`     | Access class (not instance)          |
| `@abstractmethod`  | Must be overridden by child class    |
| `@functools.wraps` | Preserve function metadata           |
| `@functools.lru_cache` | Cache function results          |

---

## Summary

| Concept                | Example                           | Description                    |
|------------------------|-----------------------------------|--------------------------------|
| Basic decorator        | `@decorator`                      | Wrap function with extra code  |
| With arguments         | `*args, **kwargs` in wrapper      | Handle any function signature  |
| `@functools.wraps`     | Preserve `__name__`, `__doc__`    | Keep original metadata         |
| Parameterized          | `@decorator(arg)`                 | Pass args to decorator         |
| Stacking               | `@d1` then `@d2`                 | Apply multiple decorators      |
| Class decorator        | `class Decorator:` + `__call__`   | Use class as decorator         |
| `@lru_cache`           | `@lru_cache(maxsize=None)`        | Built-in caching               |

---

**Previous:** [← 18 - Iterators and Generators](18_Iterators_and_Generators.md)
**Next:** [20 - Regular Expressions →](20_Regular_Expressions.md)
