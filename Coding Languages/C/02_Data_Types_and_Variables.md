# Chapter 2: Data Types and Variables

---

## 2.1 What is a Variable?

A **variable** is a named container that stores data in memory. Think of it like a labeled box where you keep values.

```mermaid
flowchart LR
    subgraph Memory
        A["age = 25<br/>📦 int (4 bytes)"]
        B["grade = 'A'<br/>📦 char (1 byte)"]
        C["price = 9.99<br/>📦 float (4 bytes)"]
    end
```

### Rules for Naming Variables

| Rule                                  | Valid ✅        | Invalid ❌     |
|---------------------------------------|----------------|----------------|
| Must start with letter or `_`         | `name`, `_age` | `2name`, `@x`  |
| Can contain letters, digits, `_`      | `num1`, `my_var` | `my-var`, `a b` |
| Cannot use C keywords                 | `myInt`        | `int`, `return` |
| Case-sensitive                        | `Age` ≠ `age`  | —              |

---

## 2.2 Data Types in C

```mermaid
flowchart TB
    A[C Data Types] --> B[Primary]
    A --> C[Derived]
    A --> D[User-Defined]
    A --> E[Void]
    B --> B1[int]
    B --> B2[float]
    B --> B3[double]
    B --> B4[char]
    C --> C1[Array]
    C --> C2[Pointer]
    C --> C3[Function]
    D --> D1[struct]
    D --> D2[union]
    D --> D3[enum]
    D --> D4[typedef]
```

### Primary Data Types

| Data Type  | Size (bytes) | Range                          | Format Specifier | Example           |
|------------|-------------|--------------------------------|------------------|-------------------|
| `char`     | 1           | -128 to 127                    | `%c`             | `'A'`, `'z'`     |
| `int`      | 4           | -2,147,483,648 to 2,147,483,647| `%d`             | `10`, `-5`        |
| `float`    | 4           | 3.4E-38 to 3.4E+38            | `%f`             | `3.14`, `0.5`     |
| `double`   | 8           | 1.7E-308 to 1.7E+308          | `%lf`            | `3.14159265`      |

> **Note:** Sizes may vary depending on the system. Use `sizeof()` to check.

---

## 2.3 Declaring and Initializing Variables

### Syntax

```
data_type variable_name;              // Declaration
data_type variable_name = value;      // Declaration + Initialization
```

### Example

```c
#include <stdio.h>

int main() {
    // Declaration
    int age;
    
    // Initialization
    age = 25;
    
    // Declaration + Initialization together
    float height = 5.9;
    char grade = 'A';
    double pi = 3.14159265;
    
    // Printing variables
    printf("Age: %d\n", age);
    printf("Height: %.1f\n", height);
    printf("Grade: %c\n", grade);
    printf("Pi: %.8lf\n", pi);
    
    return 0;
}
```

**Output:**
```
Age: 25
Height: 5.9
Grade: A
Pi: 3.14159265
```

### Multiple Variables in One Line

```c
int a = 10, b = 20, c = 30;
float x, y, z;    // declared but not initialized
```

---

## 2.4 Integer Types in Detail

| Type                | Size (bytes) | Range                                    | Format      |
|---------------------|-------------|------------------------------------------|-------------|
| `short`             | 2           | -32,768 to 32,767                        | `%hd`       |
| `unsigned short`    | 2           | 0 to 65,535                              | `%hu`       |
| `int`               | 4           | -2,147,483,648 to 2,147,483,647         | `%d`        |
| `unsigned int`      | 4           | 0 to 4,294,967,295                       | `%u`        |
| `long`              | 4 or 8      | -(2^31) to (2^31)-1                      | `%ld`       |
| `unsigned long`     | 4 or 8      | 0 to (2^32)-1                            | `%lu`       |
| `long long`         | 8           | -(2^63) to (2^63)-1                      | `%lld`      |
| `unsigned long long`| 8           | 0 to (2^64)-1                            | `%llu`      |

```c
#include <stdio.h>

int main() {
    short s = 100;
    int i = 100000;
    long l = 1000000L;
    long long ll = 9999999999LL;
    unsigned int u = 4000000000U;
    
    printf("short: %hd\n", s);
    printf("int: %d\n", i);
    printf("long: %ld\n", l);
    printf("long long: %lld\n", ll);
    printf("unsigned int: %u\n", u);
    
    return 0;
}
```

---

## 2.5 Character Type

A `char` stores a **single character** and uses **1 byte**. Internally, it stores the **ASCII value** (a number).

```c
#include <stdio.h>

int main() {
    char letter = 'A';
    char digit = '5';
    
    printf("Character: %c\n", letter);     // Output: A
    printf("ASCII value: %d\n", letter);   // Output: 65
    
    // You can also assign ASCII value directly
    char ch = 66;   // 'B'
    printf("Character: %c\n", ch);         // Output: B
    
    return 0;
}
```

### Common ASCII Values

| Character | ASCII | Character | ASCII | Character | ASCII |
|-----------|-------|-----------|-------|-----------|-------|
| `'0'`     | 48    | `'A'`     | 65    | `'a'`     | 97    |
| `'1'`     | 49    | `'B'`     | 66    | `'b'`     | 98    |
| `'9'`     | 57    | `'Z'`     | 90    | `'z'`     | 122   |
| `' '`     | 32    | `'\n'`    | 10    | `'\0'`    | 0     |

---

## 2.6 Float vs Double

| Feature       | `float`        | `double`         |
|---------------|----------------|------------------|
| Size          | 4 bytes        | 8 bytes          |
| Precision     | 6-7 digits     | 15-16 digits     |
| Suffix        | `3.14f`        | `3.14` (default) |
| Format        | `%f`           | `%lf`            |

```c
#include <stdio.h>

int main() {
    float f = 3.141592653589793f;
    double d = 3.141592653589793;
    
    printf("float:  %.15f\n", f);   // Less precise
    printf("double: %.15lf\n", d);  // More precise
    
    return 0;
}
```

**Output:**
```
float:  3.141592741012573
double: 3.141592653589793
```

> **Tip:** Use `double` when you need high precision (scientific calculations). Use `float` when memory is limited (embedded systems).

---

## 2.7 sizeof Operator

`sizeof` tells you how many **bytes** a data type or variable uses in memory.

```c
#include <stdio.h>

int main() {
    printf("char:      %zu bytes\n", sizeof(char));
    printf("int:       %zu bytes\n", sizeof(int));
    printf("float:     %zu bytes\n", sizeof(float));
    printf("double:    %zu bytes\n", sizeof(double));
    printf("long:      %zu bytes\n", sizeof(long));
    printf("long long: %zu bytes\n", sizeof(long long));
    
    // sizeof with variable
    int num = 42;
    printf("num:       %zu bytes\n", sizeof(num));
    
    return 0;
}
```

**Typical Output (64-bit system):**
```
char:      1 bytes
int:       4 bytes
float:     4 bytes
double:    8 bytes
long:      4 bytes
long long: 8 bytes
num:       4 bytes
```

---

## 2.8 Constants

Constants are variables whose values **cannot be changed** after assignment.

### Method 1: Using `const` keyword

```c
#include <stdio.h>

int main() {
    const float PI = 3.14159;
    const int MAX_SIZE = 100;
    
    printf("PI = %f\n", PI);
    printf("MAX = %d\n", MAX_SIZE);
    
    // PI = 3.14;  // ❌ ERROR: cannot modify a const variable
    
    return 0;
}
```

### Method 2: Using `#define` (Preprocessor)

```c
#include <stdio.h>

#define PI 3.14159
#define MAX_SIZE 100

int main() {
    printf("PI = %f\n", PI);
    printf("MAX = %d\n", MAX_SIZE);
    return 0;
}
```

### Difference: `const` vs `#define`

| Feature      | `const`                     | `#define`                   |
|-------------|-----------------------------|-----------------------------|
| Type         | Has a data type             | No data type (text replace) |
| Scope        | Block-level scope           | Global (from definition)    |
| Memory       | Uses memory                 | No memory used              |
| Debugging    | Easier to debug             | Harder to debug             |

---

## 2.9 Type Conversion (Casting)

### Implicit Conversion (Automatic)

C automatically converts a smaller type to a larger type when needed.

```mermaid
flowchart LR
    A[char] --> B[short]
    B --> C[int]
    C --> D[long]
    D --> E[float]
    E --> F[double]
    style A fill:#e8f5e9
    style F fill:#ffebee
```

```c
#include <stdio.h>

int main() {
    int num = 10;
    float result;
    
    result = num;  // int → float (automatic)
    printf("result = %f\n", result);  // 10.000000
    
    // Mixing types in expression
    int a = 5, b = 2;
    float c = a / b;      // Integer division! Result: 2.000000
    float d = (float)a / b; // Correct: 2.500000
    
    printf("c = %f\n", c);
    printf("d = %f\n", d);
    
    return 0;
}
```

### Explicit Conversion (Type Casting)

You manually convert one type to another using `(type)`.

```c
#include <stdio.h>

int main() {
    double price = 99.99;
    int rounded = (int)price;    // double → int (loses decimal)
    
    printf("Price: %lf\n", price);      // 99.990000
    printf("Rounded: %d\n", rounded);   // 99
    
    char ch = 'A';
    int ascii = (int)ch;
    printf("ASCII of %c = %d\n", ch, ascii);  // ASCII of A = 65
    
    return 0;
}
```

> **Warning:** Converting from a larger type to smaller type may lose data!

---

## 2.10 Input with scanf

`scanf()` reads input from the user.

```c
#include <stdio.h>

int main() {
    int age;
    float height;
    char grade;
    
    printf("Enter your age: ");
    scanf("%d", &age);          // & is required!
    
    printf("Enter your height: ");
    scanf("%f", &height);
    
    printf("Enter your grade: ");
    scanf(" %c", &grade);       // Space before %c skips whitespace
    
    printf("\nAge: %d\n", age);
    printf("Height: %.1f\n", height);
    printf("Grade: %c\n", grade);
    
    return 0;
}
```

### Format Specifiers Summary

| Specifier | Data Type         | Example           |
|-----------|-------------------|-------------------|
| `%d`      | int               | `scanf("%d", &x)` |
| `%f`      | float             | `scanf("%f", &x)` |
| `%lf`     | double            | `scanf("%lf", &x)`|
| `%c`      | char              | `scanf(" %c", &x)`|
| `%s`      | string (char[])   | `scanf("%s", str)` |
| `%ld`     | long              | `scanf("%ld", &x)` |
| `%lld`    | long long         | `scanf("%lld", &x)`|

> **Important:** Always use `&` (address-of operator) with `scanf()` — except for strings.

---

## Summary

```c
// Quick Reference
int     num = 10;       // Whole numbers
float   f   = 3.14f;    // Decimal (less precise)
double  d   = 3.14;     // Decimal (more precise)
char    c   = 'A';      // Single character

const int MAX = 100;    // Constant
#define PI 3.14         // Macro constant

printf("%d", num);      // Output
scanf("%d", &num);      // Input
sizeof(int);            // Size in bytes
(float)num;             // Type casting
```

---

[← Previous: Chapter 1 — Introduction](01_Introduction_and_Setup.md) | [Next: Chapter 3 — Operators →](03_Operators.md)
