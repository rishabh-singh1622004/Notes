# Chapter 8: Structures, Unions, and Enums

---

## 8.1 What is a Structure?

A **structure** (`struct`) groups **different data types** together under one name. Think of it as a custom data type that holds related information.

```mermaid
flowchart LR
    subgraph "struct Student"
        A["char name[50]"]
        B["int age"]
        C["float gpa"]
        D["int rollNo"]
    end
```

### Why Structures?

Without a structure, you'd need separate variables for each student:
```c
// Messy — for just ONE student
char name1[50]; int age1; float gpa1;
char name2[50]; int age2; float gpa2;
// Imagine 100 students...
```

With a structure:
```c
struct Student s1, s2;  // Clean and organized!
```

---

## 8.2 Defining and Using Structures

### Syntax
```c
struct StructureName {
    data_type member1;
    data_type member2;
    // ...
};
```

### Example

```c
#include <stdio.h>
#include <string.h>

// Define structure
struct Student {
    char name[50];
    int age;
    float gpa;
    int rollNo;
};

int main() {
    // Declare and initialize
    struct Student s1;
    
    // Assign values using dot (.) operator
    strcpy(s1.name, "Alice");
    s1.age = 20;
    s1.gpa = 3.8;
    s1.rollNo = 101;
    
    // Print
    printf("Name: %s\n", s1.name);
    printf("Age: %d\n", s1.age);
    printf("GPA: %.1f\n", s1.gpa);
    printf("Roll No: %d\n", s1.rollNo);
    
    return 0;
}
```

**Output:**
```
Name: Alice
Age: 20
GPA: 3.8
Roll No: 101
```

### Initialize at Declaration

```c
struct Student s2 = {"Bob", 21, 3.5, 102};
```

---

## 8.3 Accessing Members

Use the **dot operator (`.`)** to access members.

```c
struct Point {
    int x;
    int y;
};

int main() {
    struct Point p1 = {10, 20};
    
    printf("x = %d\n", p1.x);   // 10
    printf("y = %d\n", p1.y);   // 20
    
    p1.x = 30;   // Modify
    printf("New x = %d\n", p1.x);   // 30
    
    return 0;
}
```

---

## 8.4 Array of Structures

Store multiple records using an array of structures.

```c
#include <stdio.h>
#include <string.h>

struct Student {
    char name[50];
    int marks;
};

int main() {
    struct Student students[3] = {
        {"Alice", 95},
        {"Bob", 82},
        {"Charlie", 78}
    };
    
    printf("%-15s %s\n", "Name", "Marks");
    printf("%-15s %s\n", "----", "-----");
    
    for (int i = 0; i < 3; i++) {
        printf("%-15s %d\n", students[i].name, students[i].marks);
    }
    
    // Find highest marks
    int maxIdx = 0;
    for (int i = 1; i < 3; i++) {
        if (students[i].marks > students[maxIdx].marks)
            maxIdx = i;
    }
    printf("\nTopper: %s (%d marks)\n", students[maxIdx].name, students[maxIdx].marks);
    
    return 0;
}
```

**Output:**
```
Name            Marks
----            -----
Alice           95
Bob             82
Charlie         78

Topper: Alice (95 marks)
```

---

## 8.5 Structures and Functions

### Pass Structure to Function

```c
#include <stdio.h>

struct Rectangle {
    float length;
    float width;
};

// Pass by value (copy)
float area(struct Rectangle r) {
    return r.length * r.width;
}

// Pass by reference (pointer) — more efficient
void scale(struct Rectangle *r, float factor) {
    r->length *= factor;   // Use -> with pointers
    r->width *= factor;
}

int main() {
    struct Rectangle rect = {10.0, 5.0};
    
    printf("Area: %.2f\n", area(rect));   // 50.00
    
    scale(&rect, 2.0);
    printf("After scaling 2x:\n");
    printf("Length: %.1f, Width: %.1f\n", rect.length, rect.width);
    printf("New Area: %.2f\n", area(rect));
    
    return 0;
}
```

### Arrow Operator (→)

| Syntax      | Use With        | Example       |
|------------|-----------------|---------------|
| `.`         | Structure variable | `s1.name`  |
| `->`        | Structure pointer  | `ptr->name`|

```c
struct Student s1 = {"Alice", 20, 3.8, 101};
struct Student *ptr = &s1;

// These are equivalent:
printf("%s\n", s1.name);      // Using dot
printf("%s\n", ptr->name);    // Using arrow
printf("%s\n", (*ptr).name);  // Dereference + dot
```

---

## 8.6 Nested Structures

A structure inside another structure.

```c
#include <stdio.h>

struct Date {
    int day;
    int month;
    int year;
};

struct Employee {
    char name[50];
    int id;
    struct Date joinDate;   // Nested structure
};

int main() {
    struct Employee emp = {"John", 1001, {15, 6, 2023}};
    
    printf("Name: %s\n", emp.name);
    printf("ID: %d\n", emp.id);
    printf("Join Date: %02d/%02d/%d\n", 
           emp.joinDate.day, emp.joinDate.month, emp.joinDate.year);
    
    return 0;
}
```

**Output:**
```
Name: John
ID: 1001
Join Date: 15/06/2023
```

---

## 8.7 typedef with Structures

`typedef` creates an **alias** (shortcut name) for a type, so you don't have to write `struct` every time.

```c
#include <stdio.h>

// Without typedef
struct Point {
    int x, y;
};
// Usage: struct Point p1;

// With typedef
typedef struct {
    int x, y;
} Point;
// Usage: Point p1;   ← much cleaner!

int main() {
    Point p1 = {10, 20};
    Point p2 = {30, 40};
    
    printf("P1: (%d, %d)\n", p1.x, p1.y);
    printf("P2: (%d, %d)\n", p2.x, p2.y);
    
    return 0;
}
```

### typedef with Other Types

```c
typedef unsigned long ulong;
typedef char* String;

ulong bigNumber = 1000000UL;
String name = "Hello";
```

---

## 8.8 Unions

A **union** is like a structure, but all members **share the same memory**. Only **one member** can hold a value at a time.

```mermaid
flowchart TB
    subgraph "struct (separate memory)"
        A["int i (4 bytes)"]
        B["float f (4 bytes)"]
        C["char c (1 byte)"]
        D["Total: 9+ bytes"]
    end
    subgraph "union (shared memory)"
        E["int i"]
        F["float f"]
        G["char c"]
        H["All share same 4 bytes"]
    end
    E -.-> H
    F -.-> H
    G -.-> H
```

```c
#include <stdio.h>

union Data {
    int i;
    float f;
    char c;
};

int main() {
    union Data d;
    
    printf("Size of union: %zu bytes\n", sizeof(d));  // 4 (size of largest member)
    
    d.i = 42;
    printf("d.i = %d\n", d.i);     // 42 ✅
    
    d.f = 3.14;                      // Overwrites d.i!
    printf("d.f = %.2f\n", d.f);    // 3.14 ✅
    printf("d.i = %d\n", d.i);     // Garbage! ❌ (overwritten)
    
    d.c = 'A';                       // Overwrites d.f!
    printf("d.c = %c\n", d.c);     // A ✅
    
    return 0;
}
```

### struct vs union

| Feature     | `struct`                    | `union`                     |
|------------|-----------------------------|-----------------------------|
| Memory      | Each member gets own space  | All members share space     |
| Size        | Sum of all member sizes     | Size of largest member      |
| Access      | All members at once         | Only one member at a time   |
| Use case    | Related data together       | One of many possible types  |

### Practical Use of Union

```c
#include <stdio.h>

// A value that can be int, float, or string
typedef struct {
    int type;   // 0=int, 1=float, 2=string
    union {
        int intVal;
        float floatVal;
        char strVal[20];
    } value;
} Variant;

int main() {
    Variant v1 = {0, .value.intVal = 42};
    Variant v2 = {1, .value.floatVal = 3.14};
    
    if (v1.type == 0)
        printf("Int: %d\n", v1.value.intVal);
    if (v2.type == 1)
        printf("Float: %.2f\n", v2.value.floatVal);
    
    return 0;
}
```

---

## 8.9 Enumerations (enum)

An **enum** defines a set of named **integer constants**. Makes code more readable.

```c
#include <stdio.h>

// Define enum
enum Day {
    SUNDAY,     // 0
    MONDAY,     // 1
    TUESDAY,    // 2
    WEDNESDAY,  // 3
    THURSDAY,   // 4
    FRIDAY,     // 5
    SATURDAY    // 6
};

int main() {
    enum Day today = WEDNESDAY;
    
    printf("Day number: %d\n", today);   // 3
    
    if (today == SATURDAY || today == SUNDAY) {
        printf("It's the weekend!\n");
    } else {
        printf("It's a weekday.\n");
    }
    
    return 0;
}
```

### Custom Values

```c
enum StatusCode {
    OK = 200,
    NOT_FOUND = 404,
    ERROR = 500
};

enum Month {
    JAN = 1, FEB, MAR, APR, MAY, JUN,  // FEB=2, MAR=3, ...
    JUL, AUG, SEP, OCT, NOV, DEC
};
```

### Enum vs #define

| Feature     | `enum`              | `#define`           |
|------------|---------------------|---------------------|
| Type        | Has a type          | No type             |
| Debugging   | Shows name in debugger | Shows number only |
| Scope       | Block scope         | File scope          |
| Grouping    | Naturally grouped   | Separate macros     |

---

## 8.10 Bit Fields

Allow you to specify the **number of bits** each member uses. Saves memory.

```c
#include <stdio.h>

struct Flags {
    unsigned int bold     : 1;   // 1 bit (0 or 1)
    unsigned int italic   : 1;   // 1 bit
    unsigned int underline: 1;   // 1 bit
    unsigned int fontSize : 5;   // 5 bits (0-31)
};

int main() {
    struct Flags f = {1, 0, 1, 12};
    
    printf("Bold: %d\n", f.bold);          // 1
    printf("Italic: %d\n", f.italic);      // 0
    printf("Underline: %d\n", f.underline);// 1
    printf("Font Size: %d\n", f.fontSize); // 12
    printf("Total size: %zu bytes\n", sizeof(f));   // Usually 4
    
    return 0;
}
```

---

## Summary

```c
// Structure
struct Student {
    char name[50];
    int age;
};
struct Student s1 = {"Alice", 20};
s1.age;         // Dot operator
ptr->age;       // Arrow operator (with pointer)

// typedef
typedef struct { int x, y; } Point;
Point p = {10, 20};

// Union — shared memory
union Data { int i; float f; };

// Enum — named constants
enum Color { RED, GREEN, BLUE };

// Bit fields — memory efficient
struct Flags { unsigned int flag : 1; };
```

---

[← Previous: Chapter 7 — Pointers](07_Pointers.md) | [Next: Chapter 9 — Dynamic Memory & File I/O →](09_Dynamic_Memory_and_File_IO.md)
