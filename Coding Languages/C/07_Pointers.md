# Chapter 7: Pointers

---

## 7.1 What is a Pointer?

A **pointer** is a variable that stores the **memory address** of another variable instead of a value.

```mermaid
flowchart LR
    subgraph Memory
        A["num = 25\nAddress: 1000"]
        B["ptr = 1000\nAddress: 2000"]
    end
    B -->|"points to"| A
```

Think of it like this:
- A **variable** is a house (stores a value)
- A **pointer** is a piece of paper with the house's **address** written on it

---

## 7.2 Why Use Pointers?

| Use Case                        | Description                                    |
|--------------------------------|------------------------------------------------|
| Pass by reference              | Modify original variables in functions          |
| Dynamic memory allocation      | Create memory at runtime (`malloc`, `calloc`)   |
| Efficient array/string handling| Arrays are internally pointers                  |
| Data structures                | Linked lists, trees, graphs                     |
| Function pointers              | Pass functions as arguments                     |

---

## 7.3 Declaring and Using Pointers

### Two Key Operators

| Operator | Name             | Purpose                           | Example            |
|----------|------------------|-----------------------------------|---------------------|
| `&`      | Address-of       | Gets the address of a variable    | `&num` → `0x1000`  |
| `*`      | Dereference      | Gets the value at an address      | `*ptr` → `25`      |

```c
#include <stdio.h>

int main() {
    int num = 25;
    int *ptr;        // Declare a pointer to int
    
    ptr = &num;      // ptr now holds the address of num
    
    printf("Value of num: %d\n", num);        // 25
    printf("Address of num: %p\n", &num);     // e.g., 0x7ffc1234
    printf("Value of ptr: %p\n", ptr);        // Same address
    printf("Value at ptr (*ptr): %d\n", *ptr); // 25 (dereferenced)
    
    // Modify value through pointer
    *ptr = 100;
    printf("num after *ptr = 100: %d\n", num); // 100
    
    return 0;
}
```

```mermaid
flowchart TD
    A["int num = 25"] -->|"&num gives address"| B["ptr = &num"]
    B -->|"*ptr gives value"| C["*ptr = 25"]
    
    D["*ptr = 100"] -->|"modifies"| E["num = 100"]
```

---

## 7.4 Pointer Types

A pointer must match the type of the variable it points to.

```c
int *ip;       // Pointer to int
float *fp;     // Pointer to float
char *cp;      // Pointer to char
double *dp;    // Pointer to double
```

```c
#include <stdio.h>

int main() {
    int a = 10;
    float b = 3.14;
    char c = 'X';
    
    int *pa = &a;
    float *pb = &b;
    char *pc = &c;
    
    printf("int:   %d\n", *pa);    // 10
    printf("float: %.2f\n", *pb);  // 3.14
    printf("char:  %c\n", *pc);    // X
    
    return 0;
}
```

---

## 7.5 NULL Pointer

A pointer that **points to nothing**. Always initialize pointers to `NULL` if they don't point to anything yet.

```c
#include <stdio.h>

int main() {
    int *ptr = NULL;   // Points to nothing
    
    if (ptr == NULL) {
        printf("Pointer is NULL — not pointing to anything.\n");
    }
    
    // Never dereference a NULL pointer!
    // *ptr = 10;   // ❌ CRASH! Segmentation fault
    
    int num = 42;
    ptr = &num;    // Now it points to something
    printf("Value: %d\n", *ptr);   // 42
    
    return 0;
}
```

> **Rule:** Always check if a pointer is `NULL` before using `*ptr`.

---

## 7.6 Pointer Arithmetic

You can perform arithmetic on pointers. The pointer moves by the **size of the data type**.

```c
#include <stdio.h>

int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int *ptr = arr;   // Points to arr[0]
    
    printf("ptr      → %d\n", *ptr);       // 10 (arr[0])
    printf("ptr + 1  → %d\n", *(ptr + 1)); // 20 (arr[1])
    printf("ptr + 2  → %d\n", *(ptr + 2)); // 30 (arr[2])
    
    ptr++;   // Move to next element
    printf("After ptr++: %d\n", *ptr);     // 20
    
    ptr += 2;  // Move 2 elements forward
    printf("After ptr+=2: %d\n", *ptr);    // 40
    
    return 0;
}
```

```mermaid
flowchart LR
    subgraph "int arr[5]"
        A["arr[0]\n10\n+0"] --- B["arr[1]\n20\n+4"] --- C["arr[2]\n30\n+8"] --- D["arr[3]\n40\n+12"] --- E["arr[4]\n50\n+16"]
    end
    
    P1["ptr"] -.->|"initially"| A
    P2["ptr+1"] -.-> B
    P3["ptr+2"] -.-> C
```

| Operation | Meaning                                  |
|-----------|------------------------------------------|
| `ptr++`   | Move to next element                     |
| `ptr--`   | Move to previous element                 |
| `ptr + n` | Move n elements forward                  |
| `ptr - n` | Move n elements backward                 |
| `p2 - p1` | Number of elements between two pointers  |

---

## 7.7 Pointers and Arrays

An array name is essentially a **pointer to the first element**.

```c
#include <stdio.h>

int main() {
    int arr[] = {10, 20, 30, 40, 50};
    
    // These are equivalent
    printf("arr[0] = %d\n", arr[0]);       // 10
    printf("*arr   = %d\n", *arr);         // 10
    
    printf("arr[2] = %d\n", arr[2]);       // 30
    printf("*(arr+2) = %d\n", *(arr+2));   // 30
    
    // Traverse array using pointer
    int *ptr = arr;
    printf("\nUsing pointer:\n");
    for (int i = 0; i < 5; i++) {
        printf("arr[%d] = %d\n", i, *(ptr + i));
    }
    
    return 0;
}
```

### Key Relationship

```
arr[i]  ===  *(arr + i)
&arr[i] ===  arr + i
```

---

## 7.8 Pass by Reference (Using Pointers)

Pointers let you **modify original variables** inside functions.

```c
#include <stdio.h>

// Pass by value — does NOT work
void swapWrong(int a, int b) {
    int temp = a;
    a = b;
    b = temp;
}

// Pass by reference — WORKS!
void swapRight(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main() {
    int x = 10, y = 20;
    
    printf("Before swap: x=%d, y=%d\n", x, y);
    
    swapWrong(x, y);
    printf("After swapWrong: x=%d, y=%d\n", x, y);   // No change!
    
    swapRight(&x, &y);
    printf("After swapRight: x=%d, y=%d\n", x, y);    // Swapped!
    
    return 0;
}
```

**Output:**
```
Before swap: x=10, y=20
After swapWrong: x=10, y=20
After swapRight: x=20, y=10
```

```mermaid
flowchart LR
    subgraph "main()"
        X["x = 10"] 
        Y["y = 20"]
    end
    subgraph "swapRight(&x, &y)"
        A["*a → x"] 
        B["*b → y"]
    end
    X -.->|"&x"| A
    Y -.->|"&y"| B
```

---

## 7.9 Pointer to Pointer (Double Pointer)

A pointer that stores the address of **another pointer**.

```c
#include <stdio.h>

int main() {
    int num = 42;
    int *ptr = &num;       // Pointer to num
    int **pptr = &ptr;     // Pointer to ptr
    
    printf("num = %d\n", num);          // 42
    printf("*ptr = %d\n", *ptr);        // 42
    printf("**pptr = %d\n", **pptr);    // 42
    
    printf("\nAddresses:\n");
    printf("&num  = %p\n", &num);       // Address of num
    printf("ptr   = %p\n", ptr);        // Same as &num
    printf("&ptr  = %p\n", &ptr);       // Address of ptr
    printf("pptr  = %p\n", pptr);       // Same as &ptr
    
    return 0;
}
```

```mermaid
flowchart LR
    A["num = 42\nAddr: 1000"] 
    B["ptr = 1000\nAddr: 2000"]
    C["pptr = 2000\nAddr: 3000"]
    C -->|"*pptr"| B -->|"*ptr"| A
```

---

## 7.10 Pointers and Strings

Strings can be accessed using pointers.

```c
#include <stdio.h>

int main() {
    char str[] = "Hello";
    char *ptr = str;
    
    // Print each character using pointer
    while (*ptr != '\0') {
        printf("%c ", *ptr);
        ptr++;
    }
    printf("\n");
    
    // String literal pointer
    char *message = "World";
    printf("%s\n", message);
    
    return 0;
}
```

**Output:**
```
H e l l o 
World
```

### String Length Using Pointer

```c
#include <stdio.h>

int stringLength(char *str) {
    int len = 0;
    while (*str != '\0') {
        len++;
        str++;
    }
    return len;
}

int main() {
    char text[] = "Programming";
    printf("Length: %d\n", stringLength(text));   // 11
    return 0;
}
```

---

## 7.11 Array of Pointers

```c
#include <stdio.h>

int main() {
    // Array of string pointers
    char *colors[] = {"Red", "Green", "Blue", "Yellow"};
    int size = sizeof(colors) / sizeof(colors[0]);
    
    for (int i = 0; i < size; i++) {
        printf("Color %d: %s\n", i + 1, colors[i]);
    }
    
    return 0;
}
```

**Output:**
```
Color 1: Red
Color 2: Green
Color 3: Blue
Color 4: Yellow
```

---

## 7.12 Function Pointers

Pointers can point to **functions** too! This allows you to pass functions as arguments.

```c
#include <stdio.h>

int add(int a, int b) { return a + b; }
int subtract(int a, int b) { return a - b; }

int main() {
    // Declare function pointer
    int (*operation)(int, int);
    
    operation = add;
    printf("Add: %d\n", operation(10, 5));       // 15
    
    operation = subtract;
    printf("Subtract: %d\n", operation(10, 5));  // 5
    
    return 0;
}
```

### Passing Function as Argument

```c
#include <stdio.h>

int add(int a, int b) { return a + b; }
int multiply(int a, int b) { return a * b; }

void compute(int x, int y, int (*func)(int, int)) {
    printf("Result: %d\n", func(x, y));
}

int main() {
    compute(5, 3, add);       // Result: 8
    compute(5, 3, multiply);  // Result: 15
    return 0;
}
```

---

## 7.13 Common Pointer Mistakes

| Mistake                        | Problem                         | Fix                     |
|-------------------------------|----------------------------------|--------------------------|
| Uninitialized pointer          | Points to random memory         | Initialize to `NULL`     |
| Dereferencing NULL             | Crash (segfault)                | Check `if (ptr != NULL)` |
| Dangling pointer               | Points to freed/deallocated memory | Set to `NULL` after free |
| Wrong pointer type             | Undefined behavior              | Match types              |

```c
// ❌ Bad: Uninitialized pointer
int *p;
*p = 10;   // CRASH!

// ✅ Good: Proper initialization
int num = 10;
int *p = &num;
*p = 20;   // Safe
```

---

## Summary

```c
int num = 42;
int *ptr = &num;        // Pointer declaration + initialization

// Operators
&num                    // Address of num
*ptr                    // Value at address (dereference)

// Pointer types
int *ip;   float *fp;   char *cp;   void *vp;

// NULL pointer
int *ptr = NULL;

// Pointer arithmetic
ptr++;   ptr--;   ptr + n;   *(ptr + i) == arr[i]

// Pass by reference
void func(int *p) { *p = 100; }

// Double pointer
int **pp = &ptr;

// Function pointer
int (*fp)(int, int) = &add;
```

---

[← Previous: Chapter 6 — Arrays & Strings](06_Arrays_and_Strings.md) | [Next: Chapter 8 — Structures & Unions →](08_Structures_and_Unions.md)
