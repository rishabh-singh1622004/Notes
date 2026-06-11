# 15 - Exception Handling

## What are Exceptions?

An **exception** is an error that occurs **during program execution**. Without handling, it crashes your program.

```python
# This crashes the program!
print(10 / 0)  # ZeroDivisionError: division by zero
```

```mermaid
flowchart TD
    A["Code runs normally"] --> B{"Error occurs?"}
    B -->|No| C["Continue execution"]
    B -->|Yes| D{"Exception handled?"}
    D -->|Yes| E["Handle error gracefully"]
    D -->|No| F["Program CRASHES! ❌"]
    E --> C
```

---

## Common Exception Types

| Exception              | When It Happens                            | Example                    |
|------------------------|--------------------------------------------|----------------------------|
| `ZeroDivisionError`   | Dividing by zero                           | `10 / 0`                   |
| `TypeError`           | Wrong data type in operation               | `"5" + 3`                  |
| `ValueError`          | Right type, wrong value                    | `int("hello")`             |
| `NameError`           | Using undefined variable                   | `print(xyz)`               |
| `IndexError`          | List index out of range                    | `[1,2,3][5]`               |
| `KeyError`            | Dictionary key not found                   | `{"a":1}["b"]`             |
| `FileNotFoundError`   | File doesn't exist                         | `open("nope.txt")`         |
| `AttributeError`      | Object doesn't have the attribute          | `"hi".append("x")`         |
| `ImportError`         | Module not found                           | `import fake_module`       |
| `IndentationError`    | Wrong indentation                          | Misaligned code            |
| `SyntaxError`         | Invalid Python syntax                      | `if True print("hi")`     |
| `OverflowError`       | Number too large                           | `math.exp(1000)`           |

---

## Try-Except Block

The `try-except` block catches and handles exceptions.

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
    print(f"Result: {result}")
except ZeroDivisionError:
    print("Error: Cannot divide by zero!")
except ValueError:
    print("Error: Please enter a valid number!")
```

```mermaid
flowchart TD
    A["try block"] --> B{"Error?"}
    B -->|No Error| C["Execute try block\nSkip except"]
    B -->|ZeroDivisionError| D["Run except\nZeroDivisionError block"]
    B -->|ValueError| E["Run except\nValueError block"]
    C --> F["Continue program"]
    D --> F
    E --> F
```

---

## Catching Multiple Exceptions

### Separate except blocks

```python
try:
    x = int(input("Enter a number: "))
    result = 10 / x
except ValueError:
    print("Not a valid number!")
except ZeroDivisionError:
    print("Cannot divide by zero!")
```

### Single except for multiple types

```python
try:
    x = int(input("Enter a number: "))
    result = 10 / x
except (ValueError, ZeroDivisionError) as e:
    print(f"Error: {e}")
```

### Catch ALL exceptions (use sparingly)

```python
try:
    # some risky code
    result = 10 / 0
except Exception as e:
    print(f"Something went wrong: {e}")
    print(f"Error type: {type(e).__name__}")
```

> **Tip:** Avoid catching all exceptions unless you have a good reason. Be specific about what you catch.

---

## The `else` Block

Runs **only if no exception occurred** in the `try` block.

```python
try:
    num = int(input("Enter a number: "))
    result = 100 / num
except ValueError:
    print("Invalid input!")
except ZeroDivisionError:
    print("Cannot divide by zero!")
else:
    # Runs only if NO exception occurred
    print(f"Result: {result}")
```

---

## The `finally` Block

Runs **no matter what** — whether an exception occurred or not. Great for cleanup.

```python
try:
    file = open("data.txt", "r")
    content = file.read()
except FileNotFoundError:
    print("File not found!")
finally:
    # This ALWAYS runs
    print("Cleanup done!")
```

### Complete Structure

```python
try:
    num = int(input("Enter a number: "))
    result = 100 / num
except ValueError:
    print("Invalid number!")
except ZeroDivisionError:
    print("Cannot divide by zero!")
else:
    print(f"Result: {result}")
finally:
    print("Execution complete.")
```

```mermaid
flowchart TD
    A["try"] --> B{"Exception?"}
    B -->|Yes| C["except\n(handle error)"]
    B -->|No| D["else\n(no error occurred)"]
    C --> E["finally\n(ALWAYS runs)"]
    D --> E
    E --> F["Continue program"]
```

---

## Raising Exceptions

Use `raise` to manually throw an exception.

```python
def set_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative!")
    if age > 150:
        raise ValueError("Age seems unrealistic!")
    print(f"Age set to {age}")

try:
    set_age(-5)
except ValueError as e:
    print(f"Error: {e}")  # Error: Age cannot be negative!
```

### Re-raising an Exception

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Logging the error...")
    raise  # re-raises the same exception
```

---

## Custom Exceptions

Create your own exception types by inheriting from `Exception`.

```python
class InsufficientFundsError(Exception):
    def __init__(self, balance, amount):
        self.balance = balance
        self.amount = amount
        super().__init__(
            f"Cannot withdraw ${amount}. Balance is ${balance}."
        )

class BankAccount:
    def __init__(self, balance):
        self.balance = balance
    
    def withdraw(self, amount):
        if amount > self.balance:
            raise InsufficientFundsError(self.balance, amount)
        self.balance -= amount
        return self.balance

# Usage
account = BankAccount(100)

try:
    account.withdraw(150)
except InsufficientFundsError as e:
    print(e)  # Cannot withdraw $150. Balance is $100.
```

---

## Exception Hierarchy

```mermaid
graph TD
    A["BaseException"] --> B["Exception"]
    A --> C["KeyboardInterrupt"]
    A --> D["SystemExit"]
    B --> E["ValueError"]
    B --> F["TypeError"]
    B --> G["KeyError"]
    B --> H["IndexError"]
    B --> I["FileNotFoundError"]
    B --> J["ZeroDivisionError"]
    B --> K["AttributeError"]
    B --> L["RuntimeError"]
```

> Always catch `Exception` (not `BaseException`) — you don't want to accidentally catch `KeyboardInterrupt` or `SystemExit`.

---

## Practical Examples

### Example 1: Safe User Input

```python
def get_integer(prompt):
    while True:
        try:
            return int(input(prompt))
        except ValueError:
            print("Please enter a valid integer!")

age = get_integer("Enter your age: ")
print(f"Your age is {age}")
```

### Example 2: Safe File Reading

```python
def read_file(filename):
    try:
        with open(filename, "r") as file:
            return file.read()
    except FileNotFoundError:
        print(f"'{filename}' not found.")
        return None
    except PermissionError:
        print(f"No permission to read '{filename}'.")
        return None

content = read_file("data.txt")
if content:
    print(content)
```

### Example 3: Safe Dictionary Access

```python
data = {"name": "Alice", "age": 25}

try:
    print(data["email"])
except KeyError:
    print("Key 'email' not found!")

# Better approach — use .get()
print(data.get("email", "No email provided"))
```

### Example 4: Division Calculator

```python
def safe_divide(a, b):
    try:
        return a / b
    except ZeroDivisionError:
        return "Cannot divide by zero"
    except TypeError:
        return "Both arguments must be numbers"

print(safe_divide(10, 3))     # 3.333...
print(safe_divide(10, 0))     # Cannot divide by zero
print(safe_divide("10", 3))   # Both arguments must be numbers
```

---

## Best Practices

```python
# ✅ DO: Be specific about exceptions
try:
    value = int(input("Enter number: "))
except ValueError:
    print("Invalid number")

# ❌ DON'T: Catch everything silently
try:
    value = int(input("Enter number: "))
except:      # catches EVERYTHING — bad practice!
    pass     # silently ignores error — even worse!

# ✅ DO: Use else for code that should only run on success
try:
    file = open("data.txt")
except FileNotFoundError:
    print("File missing")
else:
    content = file.read()
    file.close()

# ✅ DO: Use finally for cleanup
try:
    connection = connect_to_database()
except ConnectionError:
    print("Cannot connect")
finally:
    connection.close()  # always clean up
```

---

## Summary

| Concept          | Syntax                              | Description                     |
|------------------|-------------------------------------|---------------------------------|
| `try`            | `try:`                              | Code that might fail            |
| `except`         | `except ErrorType:`                 | Handle specific error           |
| `except as`      | `except ValueError as e:`           | Capture error message           |
| `else`           | `else:`                             | Runs if no error                |
| `finally`        | `finally:`                          | Always runs (cleanup)           |
| `raise`          | `raise ValueError("msg")`          | Throw an exception              |
| Custom exception | `class MyError(Exception):`         | Create your own error type      |
| Catch multiple   | `except (Error1, Error2):`          | Handle multiple types           |

---

**Previous:** [← 14 - File Handling](14_File_Handling.md)
**Next:** [16 - OOP Basics →](16_OOP_Basics.md)
