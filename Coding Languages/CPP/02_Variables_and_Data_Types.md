# Chapter 02 — Variables & Data Types

## What is a Variable?

A **variable** is a named container that stores a value in memory. Think of it as a **labeled box** where you keep data.

```mermaid
flowchart LR
    subgraph Memory
        A["age\n(box)"] -->|stores| B["25"]
        C["name\n(box)"] -->|stores| D["'Alex'"]
    end
```

---

## Declaring Variables

**Syntax:**
```
data_type variable_name = value;
```

```cpp
#include <iostream>
using namespace std;

int main() {
    int age = 25;             // integer
    double price = 9.99;      // decimal number
    char grade = 'A';         // single character
    bool isPassed = true;     // true or false
    string name = "Alex";     // text (needs <string> or <iostream>)

    cout << "Name: " << name << endl;
    cout << "Age: " << age << endl;
    cout << "Price: " << price << endl;
    cout << "Grade: " << grade << endl;
    cout << "Passed: " << isPassed << endl;

    return 0;
}
```

**Output:**
```
Name: Alex
Age: 25
Price: 9.99
Grade: A
Passed: 1
```

> **Note:** `true` prints as `1` and `false` as `0` by default.

---

## C++ Data Types

### Fundamental Data Types

| Data Type | Size (bytes) | Range | Example |
|-----------|-------------|-------|---------|
| `int` | 4 | -2,147,483,648 to 2,147,483,647 | `int x = 10;` |
| `short` | 2 | -32,768 to 32,767 | `short s = 100;` |
| `long` | 4 or 8 | Larger than int | `long l = 100000L;` |
| `long long` | 8 | Very large numbers | `long long ll = 9999999999LL;` |
| `float` | 4 | ~7 decimal digits precision | `float f = 3.14f;` |
| `double` | 8 | ~15 decimal digits precision | `double d = 3.14159;` |
| `long double` | 12 or 16 | More precision than double | `long double ld = 3.14L;` |
| `char` | 1 | -128 to 127 (or a character) | `char c = 'A';` |
| `bool` | 1 | `true` (1) or `false` (0) | `bool b = true;` |

### Data Type Hierarchy (Size)

```mermaid
flowchart LR
    A["bool\n1 byte"] --> B["char\n1 byte"]
    B --> C["short\n2 bytes"]
    C --> D["int\n4 bytes"]
    D --> E["long\n4-8 bytes"]
    E --> F["long long\n8 bytes"]
    F --> G["float\n4 bytes"]
    G --> H["double\n8 bytes"]
```

---

## Checking Size of Data Types

Use `sizeof()` to find the size (in bytes) of any data type:

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "int:       " << sizeof(int) << " bytes" << endl;
    cout << "float:     " << sizeof(float) << " bytes" << endl;
    cout << "double:    " << sizeof(double) << " bytes" << endl;
    cout << "char:      " << sizeof(char) << " byte" << endl;
    cout << "bool:      " << sizeof(bool) << " byte" << endl;
    cout << "long long: " << sizeof(long long) << " bytes" << endl;
    return 0;
}
```

---

## Signed vs Unsigned

By default, integer types are **signed** (can hold negative values). Adding `unsigned` makes them hold **only positive values** (and doubles the positive range).

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = -10;            // OK — signed by default
    unsigned int b = 10;    // OK — only positive

    cout << "a = " << a << endl;
    cout << "b = " << b << endl;

    return 0;
}
```

| Type | Range |
|------|-------|
| `int` | -2,147,483,648 to 2,147,483,647 |
| `unsigned int` | 0 to 4,294,967,295 |

---

## Variable Declaration Rules

### ✅ Valid Names
```cpp
int age;
int _count;
int totalScore;
int player1;
```

### ❌ Invalid Names
```cpp
int 1player;    // cannot start with a digit
int my age;     // no spaces allowed
int int;        // cannot use a keyword
int my-score;   // no hyphens
```

### Naming Rules:
1. Can contain **letters**, **digits**, and **underscores** (`_`)
2. Must **start** with a letter or underscore
3. **Case-sensitive** — `age` and `Age` are different
4. Cannot use **C++ keywords** (like `int`, `return`, `class`)

---

## Constants

A **constant** is a variable whose value **cannot be changed** after it's set.

### Using `const`
```cpp
#include <iostream>
using namespace std;

int main() {
    const double PI = 3.14159;
    cout << "PI = " << PI << endl;

    // PI = 3.14;  // ❌ ERROR! Cannot modify a const variable

    return 0;
}
```

### Using `constexpr` (C++11)
```cpp
constexpr int MAX_SIZE = 100;   // value must be known at compile time
```

> **Tip:** Use `const` for values that shouldn't change. Use `constexpr` when the value is known at compile time.

---

## Type Modifiers Summary

| Modifier | Meaning |
|----------|---------|
| `signed` | Can hold negative and positive (default) |
| `unsigned` | Only positive values |
| `short` | Smaller range |
| `long` | Larger range |

```cpp
unsigned short int x = 500;
long long int bigNumber = 123456789012345LL;
```

---

## Type Conversion (Casting)

### Implicit Conversion (Automatic)
The compiler automatically converts a **smaller type** to a **larger type**.

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10;
    double b = a;     // int → double (automatic)
    cout << b << endl; // Output: 10

    double x = 9.99;
    int y = x;         // double → int (data loss! decimal is cut off)
    cout << y << endl;  // Output: 9

    return 0;
}
```

```mermaid
flowchart LR
    A["int (10)"] -->|"Implicit\n(safe)"| B["double (10.0)"]
    C["double (9.99)"] -->|"Implicit\n(data loss!)"| D["int (9)"]
```

### Explicit Conversion (Manual Casting)

```cpp
#include <iostream>
using namespace std;

int main() {
    double price = 9.99;

    // C-style cast
    int p1 = (int)price;

    // C++ style cast (recommended)
    int p2 = static_cast<int>(price);

    cout << "p1 = " << p1 << endl;  // 9
    cout << "p2 = " << p2 << endl;  // 9

    return 0;
}
```

---

## The `auto` Keyword (C++11)

The `auto` keyword lets the compiler **figure out the type** for you:

```cpp
#include <iostream>
using namespace std;

int main() {
    auto x = 10;       // int
    auto y = 3.14;     // double
    auto z = 'A';      // char
    auto name = "Alex"; // const char*

    cout << x << " " << y << " " << z << " " << name << endl;
    return 0;
}
```

> **Note:** `auto` doesn't mean "any type" — the type is decided at compile time and cannot change.

---

## String Type

Strings in C++ can be handled using the `string` class from the standard library:

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string firstName = "John";
    string lastName = "Doe";
    string fullName = firstName + " " + lastName;  // concatenation

    cout << fullName << endl;           // John Doe
    cout << "Length: " << fullName.length() << endl;  // 8

    return 0;
}
```

---

## Taking String Input

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string name;

    // cin reads only one word (stops at space)
    cout << "Enter first name: ";
    cin >> name;
    cout << "Hello, " << name << endl;

    // getline reads the entire line (including spaces)
    cin.ignore();  // clear the newline left by cin
    cout << "Enter full name: ";
    getline(cin, name);
    cout << "Hello, " << name << endl;

    return 0;
}
```

---

## Practice Exercises

1. Declare variables of each data type and print their values and sizes.
2. Write a program to **swap two numbers** using a third variable.
3. Take the **radius** of a circle as input and calculate the **area** (`area = PI * r * r`). Use `const` for PI.
4. Create a program that converts **temperature from Celsius to Fahrenheit** (`F = C * 9/5 + 32`).

---

[⬅️ Previous: Introduction & Setup](01_Introduction_and_Setup.md) | [Next: Operators ➡️](03_Operators.md)
