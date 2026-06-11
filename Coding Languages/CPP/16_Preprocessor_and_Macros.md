# Chapter 16 — Preprocessor & Macros

## What is the Preprocessor?

The **preprocessor** runs **before** the compiler. It processes lines starting with `#` (called **directives**) — replacing text, including files, and controlling what gets compiled.

```mermaid
flowchart LR
    A["Source Code\n(.cpp)"] --> B["Preprocessor\n(handles #directives)"]
    B --> C["Processed Code"] --> D["Compiler"]
```

---

## 1. `#include` — Include Files

Copies the content of another file into your source code.

```cpp
#include <iostream>     // system header (from compiler's include path)
#include "myfile.h"     // your own header (from current directory)
```

| Syntax | Searches |
|--------|----------|
| `#include <file>` | System/standard library directories |
| `#include "file"` | Current directory first, then system directories |

---

## 2. `#define` — Macros

### Simple Constant

```cpp
#include <iostream>
using namespace std;

#define PI 3.14159
#define MAX_SIZE 100

int main() {
    cout << "PI = " << PI << endl;
    cout << "Max size = " << MAX_SIZE << endl;

    double area = PI * 5 * 5;
    cout << "Area = " << area << endl;

    return 0;
}
```

> The preprocessor **replaces** every `PI` with `3.14159` before compiling. It's plain text substitution.

### Function-Like Macro

```cpp
#define SQUARE(x) ((x) * (x))
#define MAX(a, b) ((a) > (b) ? (a) : (b))
#define PRINT(msg) cout << msg << endl

int main() {
    cout << SQUARE(5) << endl;     // 25
    cout << MAX(10, 20) << endl;   // 20
    PRINT("Hello!");               // Hello!
    return 0;
}
```

### Why Parentheses Matter

```cpp
#define BAD_SQUARE(x) x * x
#define GOOD_SQUARE(x) ((x) * (x))

int main() {
    cout << BAD_SQUARE(2 + 3) << endl;   // 2 + 3 * 2 + 3 = 11 ❌
    cout << GOOD_SQUARE(2 + 3) << endl;  // ((2+3) * (2+3)) = 25 ✅
    return 0;
}
```

> **Always wrap macro parameters in parentheses!**

---

## 3. `#undef` — Undefine a Macro

```cpp
#define TEMP 100
cout << TEMP << endl;   // 100

#undef TEMP
// cout << TEMP;  // ❌ Error — TEMP is no longer defined
```

---

## 4. Conditional Compilation

Compile different code based on conditions.

### `#ifdef` / `#ifndef` / `#endif`

```cpp
#include <iostream>
using namespace std;

#define DEBUG

int main() {
    #ifdef DEBUG
        cout << "Debug mode is ON" << endl;
    #endif

    #ifndef RELEASE
        cout << "Not in release mode" << endl;
    #endif

    cout << "Program running..." << endl;
    return 0;
}
```

### `#if` / `#elif` / `#else` / `#endif`

```cpp
#define VERSION 2

#if VERSION == 1
    #define GREETING "Hello v1!"
#elif VERSION == 2
    #define GREETING "Hello v2!"
#else
    #define GREETING "Unknown version"
#endif

int main() {
    cout << GREETING << endl;   // Hello v2!
    return 0;
}
```

---

## 5. Include Guards

Prevent a header file from being included **more than once** (which causes duplicate definition errors).

### Method 1: `#ifndef` Guard (Traditional)

```cpp
// myheader.h
#ifndef MYHEADER_H
#define MYHEADER_H

class MyClass {
    // ...
};

#endif   // MYHEADER_H
```

### Method 2: `#pragma once` (Modern, Simpler)

```cpp
// myheader.h
#pragma once

class MyClass {
    // ...
};
```

> Both achieve the same thing. `#pragma once` is simpler but not officially in the C++ standard (though all major compilers support it).

```mermaid
flowchart TD
    A["main.cpp\n#include 'myheader.h'\n#include 'myheader.h'"]
    B{"Include guard?"}
    B -->|"Yes"| C["Included only ONCE ✅"]
    B -->|"No"| D["Included TWICE ❌\nDuplicate definitions!"]
```

---

## 6. Predefined Macros

C++ provides built-in macros:

| Macro | Value |
|-------|-------|
| `__FILE__` | Current file name |
| `__LINE__` | Current line number |
| `__DATE__` | Compilation date |
| `__TIME__` | Compilation time |
| `__cplusplus` | C++ standard version |
| `__func__` | Current function name |

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "File: " << __FILE__ << endl;
    cout << "Line: " << __LINE__ << endl;
    cout << "Date: " << __DATE__ << endl;
    cout << "Time: " << __TIME__ << endl;
    cout << "C++ Version: " << __cplusplus << endl;
    cout << "Function: " << __func__ << endl;

    return 0;
}
```

---

## 7. `#pragma` Directives

Compiler-specific instructions.

```cpp
#pragma once              // include guard

#pragma message("Compiling main.cpp...")   // print message during compilation

// Disable specific warnings (MSVC)
#pragma warning(disable : 4996)

// Pack structs tightly (no padding)
#pragma pack(push, 1)
struct PackedStruct {
    char a;    // 1 byte
    int b;     // 4 bytes
};             // Total: 5 bytes (normally 8 with padding)
#pragma pack(pop)
```

---

## 8. Multi-line Macros

Use `\` to continue a macro on the next line.

```cpp
#define LOG_ERROR(msg) \
    do { \
        cerr << "[ERROR] " << __FILE__ << ":" << __LINE__ << " " << msg << endl; \
    } while(0)

int main() {
    LOG_ERROR("Something went wrong!");
    // [ERROR] main.cpp:10 Something went wrong!
    return 0;
}
```

> The `do { ... } while(0)` trick makes the macro behave like a single statement.

---

## 9. `#define` vs `const` vs `constexpr`

| Feature | `#define` | `const` | `constexpr` |
|---------|-----------|---------|------------|
| Type | No type (text replacement) | Has a type | Has a type |
| Scope | Global | Respects scope | Respects scope |
| Debug | Hard (no symbol) | Easy (visible in debugger) | Easy |
| When evaluated | Preprocessor time | Compile/runtime | Compile time |

```cpp
#define SIZE1 100         // macro — no type safety
const int SIZE2 = 100;    // constant — type-safe
constexpr int SIZE3 = 100; // constexpr — guaranteed compile-time
```

> **Prefer `const` and `constexpr`** over `#define` for constants. Use `#define` only for conditional compilation and include guards.

---

## 10. Header and Source File Organization

### `student.h` — Header File (declarations)
```cpp
#pragma once
#include <string>
using namespace std;

class Student {
    string name;
    int age;

public:
    Student(string n, int a);
    void display();
};
```

### `student.cpp` — Source File (definitions)
```cpp
#include "student.h"
#include <iostream>

Student::Student(string n, int a) : name(n), age(a) {}

void Student::display() {
    cout << "Name: " << name << ", Age: " << age << endl;
}
```

### `main.cpp` — Main File
```cpp
#include "student.h"

int main() {
    Student s("Alice", 20);
    s.display();
    return 0;
}
```

### Compile:
```bash
g++ -o program main.cpp student.cpp
```

---

## Summary

| Directive | Purpose |
|-----------|---------|
| `#include` | Include header files |
| `#define` | Define macros/constants |
| `#undef` | Remove a macro definition |
| `#ifdef` / `#ifndef` | Conditional compilation |
| `#if` / `#elif` / `#else` | Conditional with expressions |
| `#endif` | End conditional block |
| `#pragma once` | Include guard (modern) |
| `#pragma` | Compiler-specific instructions |

---

## Practice Exercises

1. Create a **header file** with a class declaration and a **source file** with the implementation. Use include guards.
2. Write a macro `DEBUG_LOG(msg)` that prints the message with file name and line number, but **only when `DEBUG` is defined**.
3. Use conditional compilation to create code that compiles differently on Windows vs Linux.
4. Create macros for `MIN`, `MAX`, and `ABS` with proper parentheses.

---

[⬅️ Previous: Memory Management](15_Memory_Management.md) | [Next: Lambda & Modern C++ ➡️](17_Lambda_and_Modern_CPP.md)
