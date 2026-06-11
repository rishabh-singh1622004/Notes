# Chapter 12 — Exception Handling

## What is Exception Handling?

An **exception** is an unexpected event that occurs during program execution (like dividing by zero or accessing an invalid file). Exception handling lets you **catch and handle errors gracefully** instead of crashing.

```mermaid
flowchart LR
    A["Normal Code\n(try block)"] -->|"Error occurs"| B["throw Exception"]
    B --> C["catch Block\n(Handle error)"]
    C --> D["Program continues"]
```

---

## Why Exception Handling?

Without it:
```cpp
int result = 10 / 0;   // 💥 Program crashes!
```

With it:
```cpp
try {
    int result = 10 / 0;   // This is caught
} catch (...) {
    cout << "Error handled!" << endl;   // Program survives
}
```

---

## 1. Basic `try-catch`

```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        int a = 10, b = 0;

        if (b == 0) {
            throw "Division by zero!";   // throw an exception
        }

        cout << a / b << endl;
    }
    catch (const char* msg) {   // catch the exception
        cout << "Error: " << msg << endl;
    }

    cout << "Program continues..." << endl;

    return 0;
}
```

**Output:**
```
Error: Division by zero!
Program continues...
```

### How It Works

| Keyword | Purpose |
|---------|---------|
| `try` | Wrap code that might throw an exception |
| `throw` | Signal that an error occurred |
| `catch` | Handle the thrown exception |

---

## 2. Throwing Different Types

You can throw **any type** — int, string, custom class, etc.

```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        int errorCode = 404;
        throw errorCode;
    }
    catch (int code) {
        cout << "Error code: " << code << endl;   // Error code: 404
    }

    try {
        throw string("Something went wrong!");
    }
    catch (string &msg) {
        cout << "Message: " << msg << endl;
    }

    return 0;
}
```

---

## 3. Multiple `catch` Blocks

Handle different exception types differently.

```cpp
#include <iostream>
using namespace std;

int main() {
    try {
        int choice;
        cout << "Enter 1 for int error, 2 for string error: ";
        cin >> choice;

        if (choice == 1) throw 42;
        if (choice == 2) throw string("Custom error");
        throw 3.14;   // something unexpected
    }
    catch (int e) {
        cout << "Caught int: " << e << endl;
    }
    catch (string &e) {
        cout << "Caught string: " << e << endl;
    }
    catch (...) {   // catch-all (any type)
        cout << "Caught unknown exception!" << endl;
    }

    return 0;
}
```

> **`catch (...)`** catches **any** exception type. Always put it **last**.

---

## 4. Standard Exceptions (`<stdexcept>`)

C++ provides built-in exception classes in `<stdexcept>`:

```mermaid
flowchart TD
    A["exception"] --> B["logic_error"]
    A --> C["runtime_error"]
    B --> B1["invalid_argument"]
    B --> B2["out_of_range"]
    B --> B3["domain_error"]
    C --> C1["overflow_error"]
    C --> C2["underflow_error"]
    C --> C3["range_error"]
```

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

int main() {
    try {
        throw runtime_error("A runtime error occurred!");
    }
    catch (runtime_error &e) {
        cout << "Error: " << e.what() << endl;
    }

    try {
        throw out_of_range("Index out of bounds!");
    }
    catch (exception &e) {   // base class catches all derived
        cout << "Error: " << e.what() << endl;
    }

    return 0;
}
```

**Output:**
```
Error: A runtime error occurred!
Error: Index out of bounds!
```

> **`e.what()`** returns the error message as a C-string.

---

## 5. Common Standard Exceptions

| Exception | When to Use |
|-----------|------------|
| `runtime_error` | General runtime problems |
| `logic_error` | Errors in program logic |
| `invalid_argument` | Function received an invalid argument |
| `out_of_range` | Index/value out of valid range |
| `overflow_error` | Arithmetic overflow |
| `bad_alloc` | Memory allocation failed (`new`) |

---

## 6. Custom Exception Classes

Create your own exception by inheriting from `exception` or `runtime_error`.

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

class InsufficientFundsError : public runtime_error {
    double amount;

public:
    InsufficientFundsError(double amt)
        : runtime_error("Insufficient funds!"), amount(amt) {}

    double getAmount() const { return amount; }
};

class BankAccount {
    double balance;

public:
    BankAccount(double b) : balance(b) {}

    void withdraw(double amount) {
        if (amount > balance) {
            throw InsufficientFundsError(amount);
        }
        balance -= amount;
        cout << "Withdrew $" << amount << ". Balance: $" << balance << endl;
    }
};

int main() {
    BankAccount acc(100);

    try {
        acc.withdraw(50);    // OK
        acc.withdraw(200);   // Error!
    }
    catch (InsufficientFundsError &e) {
        cout << e.what() << " Tried to withdraw: $" << e.getAmount() << endl;
    }

    return 0;
}
```

**Output:**
```
Withdrew $50. Balance: $50
Insufficient funds! Tried to withdraw: $200
```

---

## 7. Exception in Functions

Exceptions **propagate up** the call stack until caught.

```cpp
#include <iostream>
using namespace std;

void functionC() {
    cout << "In C — throwing exception" << endl;
    throw runtime_error("Error in C!");
}

void functionB() {
    cout << "In B — calling C" << endl;
    functionC();   // exception propagates from C through B
}

void functionA() {
    cout << "In A — calling B" << endl;
    functionB();   // exception propagates from B through A
}

int main() {
    try {
        functionA();
    }
    catch (runtime_error &e) {
        cout << "Caught in main: " << e.what() << endl;
    }

    return 0;
}
```

**Output:**
```
In A — calling B
In B — calling C
In C — throwing exception
Caught in main: Error in C!
```

```mermaid
flowchart BT
    A["functionC()\nthrow!"] -->|"propagates"| B["functionB()"]
    B -->|"propagates"| C["functionA()"]
    C -->|"propagates"| D["main()\ncatch here!"]
```

---

## 8. `noexcept` Specifier (C++11)

Tells the compiler a function **will not throw** any exceptions. If it does throw, `std::terminate()` is called.

```cpp
#include <iostream>
using namespace std;

void safeFunction() noexcept {
    cout << "I promise not to throw!" << endl;
}

int main() {
    safeFunction();
    return 0;
}
```

> **Use `noexcept`** for performance — the compiler can optimize when it knows exceptions won't happen.

---

## 9. Re-Throwing Exceptions

Catch an exception, do something, and then **throw it again**.

```cpp
#include <iostream>
using namespace std;

void process() {
    try {
        throw runtime_error("Original error");
    }
    catch (runtime_error &e) {
        cout << "Logging: " << e.what() << endl;
        throw;   // re-throw the same exception
    }
}

int main() {
    try {
        process();
    }
    catch (runtime_error &e) {
        cout << "Caught in main: " << e.what() << endl;
    }

    return 0;
}
```

**Output:**
```
Logging: Original error
Caught in main: Original error
```

---

## 10. Exception Safety — RAII Pattern

**RAII** (Resource Acquisition Is Initialization) ensures resources are cleaned up even when exceptions occur.

```cpp
#include <iostream>
#include <fstream>
using namespace std;

void readFile() {
    ifstream file("data.txt");   // file is opened (resource acquired)

    if (!file.is_open()) {
        throw runtime_error("Cannot open file!");
    }

    string line;
    while (getline(file, line)) {
        cout << line << endl;
    }

    // file is automatically closed when `file` goes out of scope (RAII)
    // Even if an exception is thrown, the destructor closes the file
}
```

---

## Best Practices

| Do | Don't |
|----|-------|
| Catch by **reference** (`catch (exception &e)`) | Catch by value (causes slicing) |
| Use **standard exceptions** when possible | Throw raw integers or strings |
| Keep `try` blocks **small** | Wrap entire program in one `try` |
| Use **`noexcept`** for functions that won't throw | Ignore exceptions silently |
| **Always** clean up resources | Leave memory leaks on error |
| Throw in **exceptional** situations | Use exceptions for normal flow |

---

## Practice Exercises

1. Write a function `divide(int a, int b)` that throws an exception when `b` is zero.
2. Create a custom exception `AgeException` for invalid ages (negative or > 150).
3. Write a program that reads an integer from the user and handles `invalid_argument` if they enter text.
4. Create a `Stack` class that throws `overflow_error` on full push and `underflow_error` on empty pop.
5. Write a program demonstrating exception propagation through 3 function calls.

---

[⬅️ Previous: Templates](11_Templates.md) | [Next: File Handling ➡️](13_File_Handling.md)
