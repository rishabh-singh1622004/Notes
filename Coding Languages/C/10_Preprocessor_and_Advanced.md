# Chapter 10: Preprocessor, Storage Classes & Advanced Topics

---

## Part 1: C Preprocessor

---

## 10.1 What is the Preprocessor?

The **preprocessor** processes your code **before** compilation. All preprocessor directives start with `#`.

```mermaid
flowchart LR
    A["Source Code\n(.c file)"] --> B["Preprocessor\n(handles #directives)"]
    B --> C["Expanded Code"] --> D["Compiler"]
```

---

## 10.2 #include — Include Header Files

Adds the content of a header file into your program.

```c
#include <stdio.h>     // System header (searches system directories)
#include "myheader.h"  // User header (searches current directory first)
```

### Common Header Files

| Header        | Functions/Features                          |
|--------------|---------------------------------------------|
| `<stdio.h>`  | `printf`, `scanf`, `fopen`, `fclose`        |
| `<stdlib.h>` | `malloc`, `free`, `atoi`, `exit`, `rand`    |
| `<string.h>` | `strlen`, `strcpy`, `strcmp`, `strcat`       |
| `<math.h>`   | `sqrt`, `pow`, `ceil`, `floor`, `abs`       |
| `<ctype.h>`  | `isalpha`, `isdigit`, `toupper`, `tolower`  |
| `<time.h>`   | `time`, `clock`, date/time functions        |
| `<limits.h>` | `INT_MAX`, `INT_MIN`, type limits           |
| `<stdbool.h>`| `bool`, `true`, `false` (C99+)              |

---

## 10.3 #define — Macros

### Simple Macros (Constants)

```c
#include <stdio.h>

#define PI 3.14159
#define MAX_SIZE 100
#define GREETING "Hello, World!"

int main() {
    printf("PI = %f\n", PI);
    printf("Max size = %d\n", MAX_SIZE);
    printf("%s\n", GREETING);
    
    int arr[MAX_SIZE];   // Use macro as array size
    
    return 0;
}
```

### Function-like Macros

```c
#include <stdio.h>

#define SQUARE(x) ((x) * (x))
#define MAX(a, b) ((a) > (b) ? (a) : (b))
#define MIN(a, b) ((a) < (b) ? (a) : (b))
#define ABS(x) ((x) < 0 ? -(x) : (x))

int main() {
    printf("Square of 5: %d\n", SQUARE(5));       // 25
    printf("Max(10, 20): %d\n", MAX(10, 20));     // 20
    printf("Min(10, 20): %d\n", MIN(10, 20));     // 10
    printf("Abs(-7): %d\n", ABS(-7));              // 7
    
    return 0;
}
```

> **Important:** Always wrap macro parameters in parentheses `()` to avoid unexpected behavior!

```c
// ❌ Bad macro
#define SQUARE(x) x * x
// SQUARE(3+1) → 3+1 * 3+1 → 3+3+1 = 7 (wrong!)

// ✅ Good macro
#define SQUARE(x) ((x) * (x))
// SQUARE(3+1) → ((3+1) * (3+1)) → 4 * 4 = 16 (correct!)
```

### Multi-line Macros

Use `\` to continue on the next line.

```c
#define PRINT_ARRAY(arr, n) \
    for (int i = 0; i < n; i++) { \
        printf("%d ", arr[i]); \
    } \
    printf("\n");
```

### #undef — Undefine a Macro

```c
#define TEMP 100
// ... use TEMP ...
#undef TEMP
// TEMP is no longer defined
```

---

## 10.4 Conditional Compilation

Compile certain code only if conditions are met.

```c
#include <stdio.h>

#define DEBUG 1    // Set to 0 to disable debug messages

int main() {
    int x = 42;
    
    #if DEBUG
        printf("[DEBUG] x = %d\n", x);
    #endif
    
    printf("Program running...\n");
    
    return 0;
}
```

### Directives

| Directive   | Meaning                            |
|------------|-------------------------------------|
| `#if`       | If condition is true               |
| `#elif`     | Else if                            |
| `#else`     | Else                               |
| `#endif`    | End of conditional block           |
| `#ifdef`    | If macro is defined                |
| `#ifndef`   | If macro is NOT defined            |

### Platform-Specific Code

```c
#include <stdio.h>

int main() {
    #ifdef _WIN32
        printf("Running on Windows\n");
    #elif __linux__
        printf("Running on Linux\n");
    #elif __APPLE__
        printf("Running on macOS\n");
    #else
        printf("Unknown platform\n");
    #endif
    
    return 0;
}
```

### Header Guard (Prevent Double Inclusion)

```c
// myheader.h
#ifndef MYHEADER_H
#define MYHEADER_H

// Header content here
void myFunction();

#endif
```

```mermaid
flowchart TD
    A["#include myheader.h"] --> B{"Is MYHEADER_H defined?"}
    B -- No --> C["Define MYHEADER_H"]
    C --> D["Include header content"]
    B -- Yes --> E["Skip (already included)"]
```

---

## 10.5 Other Preprocessor Directives

### #pragma

Compiler-specific instructions.

```c
#pragma once              // Alternative to header guards (non-standard but widely supported)
#pragma warning(disable:4996)  // Disable specific warning (MSVC)
```

### Predefined Macros

| Macro        | Description                     | Example Output          |
|-------------|----------------------------------|-------------------------|
| `__FILE__`  | Current file name                | `"main.c"`              |
| `__LINE__`  | Current line number              | `42`                    |
| `__DATE__`  | Compilation date                 | `"Jun 11 2026"`         |
| `__TIME__`  | Compilation time                 | `"14:30:00"`            |
| `__func__`  | Current function name            | `"main"`                |

```c
#include <stdio.h>

int main() {
    printf("File: %s\n", __FILE__);
    printf("Line: %d\n", __LINE__);
    printf("Compiled: %s %s\n", __DATE__, __TIME__);
    printf("Function: %s\n", __func__);
    return 0;
}
```

---

## Part 2: Storage Classes

---

## 10.6 Storage Classes Overview

Storage classes define the **scope**, **lifetime**, and **visibility** of variables.

| Storage Class | Keyword    | Scope     | Lifetime      | Default Value |
|--------------|------------|-----------|---------------|---------------|
| Automatic     | `auto`     | Local     | Function call | Garbage       |
| Register      | `register` | Local     | Function call | Garbage       |
| Static        | `static`   | Local     | Entire program| 0             |
| External      | `extern`   | Global    | Entire program| 0             |

---

## 10.7 auto (Default)

All local variables are `auto` by default. Rarely written explicitly.

```c
void func() {
    auto int x = 10;   // Same as: int x = 10;
    // x exists only during this function call
}
```

---

## 10.8 register

Suggests the compiler store the variable in a **CPU register** for faster access. The compiler may ignore this hint.

```c
void func() {
    register int counter;
    
    for (counter = 0; counter < 1000000; counter++) {
        // Fast loop variable
    }
    
    // Cannot use &counter — register variables have no memory address
}
```

---

## 10.9 static

- **Local static**: Retains value between function calls
- **Global static**: Limits visibility to the current file

```c
#include <stdio.h>

// Local static — keeps value between calls
void counter() {
    static int count = 0;   // Initialized once
    count++;
    printf("Call #%d\n", count);
}

// Global static — visible only in this file
static int fileLocal = 100;

int main() {
    counter();   // Call #1
    counter();   // Call #2
    counter();   // Call #3
    return 0;
}
```

---

## 10.10 extern

Declares a variable defined in **another file**. Used for sharing global variables across files.

**file1.c:**
```c
#include <stdio.h>

int sharedVar = 42;   // Definition

void printVar() {
    printf("sharedVar = %d\n", sharedVar);
}
```

**file2.c:**
```c
#include <stdio.h>

extern int sharedVar;   // Declaration (no memory allocated)
extern void printVar();

int main() {
    printf("From file2: %d\n", sharedVar);   // 42
    sharedVar = 100;
    printVar();   // sharedVar = 100
    return 0;
}
```

**Compile:**
```bash
gcc file1.c file2.c -o program
```

---

## Part 3: Advanced Topics

---

## 10.11 Command Line Arguments

```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    // argc = argument count
    // argv = argument values (array of strings)
    
    printf("Number of arguments: %d\n", argc);
    
    for (int i = 0; i < argc; i++) {
        printf("argv[%d] = %s\n", i, argv[i]);
    }
    
    return 0;
}
```

**Run:**
```bash
./program hello world 42
```

**Output:**
```
Number of arguments: 4
argv[0] = ./program
argv[1] = hello
argv[2] = world
argv[3] = 42
```

> `argv[0]` is always the **program name**.

---

## 10.12 Variable Arguments (stdarg.h)

Functions that accept a **variable number of arguments**.

```c
#include <stdio.h>
#include <stdarg.h>

// Sum of variable number of integers
int sum(int count, ...) {
    va_list args;
    va_start(args, count);
    
    int total = 0;
    for (int i = 0; i < count; i++) {
        total += va_arg(args, int);
    }
    
    va_end(args);
    return total;
}

int main() {
    printf("Sum(3, 10, 20, 30) = %d\n", sum(3, 10, 20, 30));      // 60
    printf("Sum(5, 1, 2, 3, 4, 5) = %d\n", sum(5, 1, 2, 3, 4, 5)); // 15
    return 0;
}
```

---

## 10.13 Type Qualifiers

### const — Read-only variable
```c
const int MAX = 100;
// MAX = 200;  // ❌ Error
```

### volatile — Value can change unexpectedly
```c
volatile int sensorValue;  // Hardware register, prevents optimization
```

### restrict (C99) — Pointer optimization hint
```c
void copy(int *restrict dest, const int *restrict src, int n) {
    for (int i = 0; i < n; i++)
        dest[i] = src[i];
}
```

---

## 10.14 Creating Header Files

Organize your code into multiple files.

**math_utils.h** (Header — declarations):
```c
#ifndef MATH_UTILS_H
#define MATH_UTILS_H

int add(int a, int b);
int multiply(int a, int b);
int factorial(int n);

#endif
```

**math_utils.c** (Source — definitions):
```c
#include "math_utils.h"

int add(int a, int b) {
    return a + b;
}

int multiply(int a, int b) {
    return a * b;
}

int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}
```

**main.c** (Uses the library):
```c
#include <stdio.h>
#include "math_utils.h"

int main() {
    printf("Add: %d\n", add(3, 5));
    printf("Multiply: %d\n", multiply(4, 6));
    printf("Factorial: %d\n", factorial(5));
    return 0;
}
```

**Compile:**
```bash
gcc main.c math_utils.c -o program
```

---

## 10.15 Linked List (Data Structure Preview)

A basic introduction to one of the most important data structures.

```mermaid
flowchart LR
    A["10 | •"] --> B["20 | •"] --> C["30 | •"] --> D["NULL"]
```

```c
#include <stdio.h>
#include <stdlib.h>

// Node structure
typedef struct Node {
    int data;
    struct Node *next;
} Node;

// Create a new node
Node* createNode(int data) {
    Node *newNode = (Node *)malloc(sizeof(Node));
    if (newNode == NULL) {
        printf("Memory allocation failed!\n");
        exit(1);
    }
    newNode->data = data;
    newNode->next = NULL;
    return newNode;
}

// Print linked list
void printList(Node *head) {
    Node *current = head;
    while (current != NULL) {
        printf("%d -> ", current->data);
        current = current->next;
    }
    printf("NULL\n");
}

// Free linked list
void freeList(Node *head) {
    Node *temp;
    while (head != NULL) {
        temp = head;
        head = head->next;
        free(temp);
    }
}

int main() {
    // Create nodes
    Node *head = createNode(10);
    head->next = createNode(20);
    head->next->next = createNode(30);
    
    // Print: 10 -> 20 -> 30 -> NULL
    printList(head);
    
    // Clean up
    freeList(head);
    
    return 0;
}
```

---

## 10.16 Error Handling Patterns

C doesn't have exceptions. Common patterns for error handling:

### Return Error Codes

```c
#include <stdio.h>

#define SUCCESS 0
#define ERROR_INVALID_INPUT -1
#define ERROR_OVERFLOW -2

int safeDivide(int a, int b, int *result) {
    if (b == 0) return ERROR_INVALID_INPUT;
    *result = a / b;
    return SUCCESS;
}

int main() {
    int result;
    int status = safeDivide(10, 0, &result);
    
    if (status == SUCCESS) {
        printf("Result: %d\n", result);
    } else if (status == ERROR_INVALID_INPUT) {
        printf("Error: Division by zero!\n");
    }
    
    return 0;
}
```

### errno and perror

```c
#include <stdio.h>
#include <errno.h>
#include <string.h>

int main() {
    FILE *fp = fopen("nonexistent.txt", "r");
    
    if (fp == NULL) {
        perror("fopen failed");
        // Output: fopen failed: No such file or directory
        
        printf("Error code: %d\n", errno);
        printf("Error message: %s\n", strerror(errno));
    }
    
    return 0;
}
```

---

## 10.17 Best Practices Summary

| Practice                            | Why                                    |
|------------------------------------|----------------------------------------|
| Always initialize variables        | Avoid garbage values                   |
| Check `malloc` return value        | Handle allocation failure              |
| Always `free` dynamic memory       | Prevent memory leaks                   |
| Use `const` for constants          | Prevent accidental modification        |
| Use header guards                  | Prevent double inclusion               |
| Check file pointers after `fopen`  | Handle file errors                     |
| Use `fgets` instead of `gets`      | Prevent buffer overflow                |
| Keep functions small               | Easier to read and debug               |
| Use meaningful variable names      | Self-documenting code                  |
| Compile with warnings enabled      | Catch bugs early: `gcc -Wall -Wextra`  |

---

## Summary

```c
// Preprocessor
#include <stdio.h>          // Include header
#define PI 3.14             // Macro constant
#define MAX(a,b) ((a)>(b)?(a):(b))  // Macro function
#ifdef DEBUG ... #endif     // Conditional compilation
#ifndef GUARD_H ... #endif  // Header guard

// Storage Classes
auto int x;                 // Default local (rarely used)
register int i;             // Hint for CPU register
static int count;           // Retains value / file scope
extern int shared;          // Defined in another file

// Type Qualifiers
const int MAX = 100;        // Read-only
volatile int sensor;        // May change externally

// Command Line Args
int main(int argc, char *argv[]) { }

// Error Handling
if (ptr == NULL) { perror("Error"); return 1; }
```

---

[← Previous: Chapter 9 — Dynamic Memory & File I/O](09_Dynamic_Memory_and_File_IO.md) | [Back to Index →](README.md)
