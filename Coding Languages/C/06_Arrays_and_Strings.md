# Chapter 6: Arrays and Strings

---

## 6.1 What is an Array?

An **array** is a collection of elements of the **same data type** stored in **contiguous memory** locations. Instead of creating many separate variables, you use one array.

```mermaid
flowchart LR
    subgraph "int marks[5]"
        A["marks[0]\n85"] --- B["marks[1]\n92"] --- C["marks[2]\n78"] --- D["marks[3]\n90"] --- E["marks[4]\n88"]
    end
```

| Without Array (messy)      | With Array (clean)    |
|----------------------------|-----------------------|
| `int m1, m2, m3, m4, m5;` | `int marks[5];`       |

---

## 6.2 Declaring and Initializing Arrays

### Syntax
```
data_type array_name[size];                     // Declaration
data_type array_name[size] = {v1, v2, ...};     // Declaration + Initialization
data_type array_name[] = {v1, v2, v3};          // Size auto-calculated
```

```c
#include <stdio.h>

int main() {
    // Method 1: Declare then assign
    int marks[5];
    marks[0] = 85;
    marks[1] = 92;
    marks[2] = 78;
    marks[3] = 90;
    marks[4] = 88;
    
    // Method 2: Initialize at declaration
    int scores[5] = {95, 80, 70, 85, 90};
    
    // Method 3: Partial initialization (rest become 0)
    int nums[5] = {10, 20};   // {10, 20, 0, 0, 0}
    
    // Method 4: Auto size
    int ages[] = {18, 21, 25, 30};  // Size = 4
    
    // Method 5: All zeros
    int zeros[10] = {0};
    
    return 0;
}
```

> **Important:** Array indices start from **0**, not 1!

---

## 6.3 Accessing Array Elements

```c
#include <stdio.h>

int main() {
    int marks[5] = {85, 92, 78, 90, 88};
    
    // Access individual elements
    printf("First mark: %d\n", marks[0]);    // 85
    printf("Third mark: %d\n", marks[2]);    // 78
    printf("Last mark: %d\n", marks[4]);     // 88
    
    // Modify an element
    marks[2] = 95;
    printf("Updated third mark: %d\n", marks[2]);  // 95
    
    // Print all using loop
    printf("All marks: ");
    for (int i = 0; i < 5; i++) {
        printf("%d ", marks[i]);
    }
    printf("\n");
    
    return 0;
}
```

**Output:**
```
First mark: 85
Third mark: 78
Last mark: 88
Updated third mark: 95
All marks: 85 92 95 90 88
```

> **Warning:** Accessing an index outside the array (e.g., `marks[5]` in a size-5 array) causes **undefined behavior** — no error, but unpredictable results!

---

## 6.4 Array Memory Layout

```mermaid
flowchart TB
    subgraph "Memory (int arr[4] = {10, 20, 30, 40})"
        A["Address: 1000\narr[0] = 10"] 
        B["Address: 1004\narr[1] = 20"]
        C["Address: 1008\narr[2] = 30"]
        D["Address: 1012\narr[3] = 40"]
    end
    A --> B --> C --> D
```

Each `int` takes 4 bytes. Elements are stored **next to each other** in memory.

---

## 6.5 Array Input and Common Operations

### Input from User

```c
#include <stdio.h>

int main() {
    int n;
    printf("How many numbers? ");
    scanf("%d", &n);
    
    int arr[n];   // Variable-length array (VLA)
    
    printf("Enter %d numbers:\n", n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }
    
    // Print the array
    printf("You entered: ");
    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");
    
    return 0;
}
```

### Find Sum and Average

```c
#include <stdio.h>

int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int size = sizeof(arr) / sizeof(arr[0]);
    int sum = 0;
    
    for (int i = 0; i < size; i++) {
        sum += arr[i];
    }
    
    printf("Sum = %d\n", sum);                    // 150
    printf("Average = %.2f\n", (float)sum / size); // 30.00
    
    return 0;
}
```

### Find Maximum and Minimum

```c
#include <stdio.h>

int main() {
    int arr[] = {34, 12, 78, 5, 91, 23};
    int size = sizeof(arr) / sizeof(arr[0]);
    
    int max = arr[0], min = arr[0];
    
    for (int i = 1; i < size; i++) {
        if (arr[i] > max) max = arr[i];
        if (arr[i] < min) min = arr[i];
    }
    
    printf("Maximum = %d\n", max);   // 91
    printf("Minimum = %d\n", min);   // 5
    
    return 0;
}
```

### Reverse an Array

```c
#include <stdio.h>

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int size = 5;
    
    // Swap from both ends
    for (int i = 0; i < size / 2; i++) {
        int temp = arr[i];
        arr[i] = arr[size - 1 - i];
        arr[size - 1 - i] = temp;
    }
    
    printf("Reversed: ");
    for (int i = 0; i < size; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");   // 5 4 3 2 1
    
    return 0;
}
```

---

## 6.6 Passing Arrays to Functions

Arrays are always passed **by reference** (pointer to the first element). Changes inside the function **affect the original** array.

```c
#include <stdio.h>

void printArray(int arr[], int size) {
    for (int i = 0; i < size; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");
}

void doubleArray(int arr[], int size) {
    for (int i = 0; i < size; i++) {
        arr[i] *= 2;   // Modifies original array!
    }
}

int main() {
    int nums[] = {1, 2, 3, 4, 5};
    int size = 5;
    
    printf("Original: ");
    printArray(nums, size);
    
    doubleArray(nums, size);
    
    printf("Doubled: ");
    printArray(nums, size);
    
    return 0;
}
```

**Output:**
```
Original: 1 2 3 4 5
Doubled: 2 4 6 8 10
```

> **Why pass size?** Inside the function, `sizeof(arr)` gives the pointer size, not the array size. Always pass the size separately.

---

## 6.7 Sorting: Bubble Sort

```c
#include <stdio.h>

void bubbleSort(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                // Swap
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}

int main() {
    int arr[] = {64, 34, 25, 12, 22, 11, 90};
    int n = sizeof(arr) / sizeof(arr[0]);
    
    bubbleSort(arr, n);
    
    printf("Sorted: ");
    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");
    
    return 0;
}
```

**Output:**
```
Sorted: 11 12 22 25 34 64 90
```

---

## 6.8 Multi-Dimensional Arrays (2D Arrays)

A **2D array** is like a table with rows and columns.

```mermaid
flowchart TB
    subgraph "int matrix[3][4]"
        direction LR
        subgraph "Row 0"
            A["[0][0]"] --- B["[0][1]"] --- C["[0][2]"] --- D["[0][3]"]
        end
        subgraph "Row 1"
            E["[1][0]"] --- F["[1][1]"] --- G["[1][2]"] --- H["[1][3]"]
        end
        subgraph "Row 2"
            I["[2][0]"] --- J["[2][1]"] --- K["[2][2]"] --- L["[2][3]"]
        end
    end
```

### Declaration and Initialization

```c
#include <stdio.h>

int main() {
    // 2D Array: 3 rows, 4 columns
    int matrix[3][4] = {
        {1, 2, 3, 4},      // Row 0
        {5, 6, 7, 8},      // Row 1
        {9, 10, 11, 12}    // Row 2
    };
    
    // Access element at row 1, column 2
    printf("matrix[1][2] = %d\n", matrix[1][2]);   // 7
    
    // Print entire matrix
    printf("Matrix:\n");
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 4; j++) {
            printf("%4d", matrix[i][j]);
        }
        printf("\n");
    }
    
    return 0;
}
```

**Output:**
```
matrix[1][2] = 7
Matrix:
   1   2   3   4
   5   6   7   8
   9  10  11  12
```

### Matrix Addition

```c
#include <stdio.h>

int main() {
    int a[2][2] = {{1, 2}, {3, 4}};
    int b[2][2] = {{5, 6}, {7, 8}};
    int result[2][2];
    
    // Add matrices
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++) {
            result[i][j] = a[i][j] + b[i][j];
        }
    }
    
    // Print result
    printf("Sum Matrix:\n");
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++) {
            printf("%4d", result[i][j]);
        }
        printf("\n");
    }
    
    return 0;
}
```

**Output:**
```
Sum Matrix:
   6   8
  10  12
```

---

## 6.9 Strings in C

A **string** is an array of characters ending with a **null character `\0`**.

```mermaid
flowchart LR
    subgraph "char name[] = 'Hello'"
        A["'H'"] --- B["'e'"] --- C["'l'"] --- D["'l'"] --- E["'o'"] --- F["'\\0'"]
    end
```

> C has **no string data type**. Strings are just `char` arrays!

### Declaring Strings

```c
#include <stdio.h>

int main() {
    // Method 1: Character array with size
    char name1[10] = "Hello";
    
    // Method 2: Auto size (includes \0)
    char name2[] = "Hello";   // Size = 6 (5 chars + \0)
    
    // Method 3: Character by character
    char name3[] = {'H', 'e', 'l', 'l', 'o', '\0'};
    
    // Method 4: Using pointer (read-only string)
    char *name4 = "Hello";
    
    printf("%s\n", name1);
    printf("%s\n", name2);
    printf("%s\n", name3);
    printf("%s\n", name4);
    
    return 0;
}
```

---

## 6.10 String Input and Output

```c
#include <stdio.h>

int main() {
    char name[50];
    
    // Method 1: scanf — reads until space
    printf("Enter first name: ");
    scanf("%s", name);   // No & needed for strings!
    printf("Hello, %s!\n", name);
    
    // Method 2: fgets — reads full line (including spaces)
    char fullName[100];
    printf("Enter full name: ");
    getchar();   // Clear newline from previous scanf
    fgets(fullName, sizeof(fullName), stdin);
    printf("Hello, %s", fullName);
    
    return 0;
}
```

| Function   | Reads Spaces? | Safe? | Usage                              |
|-----------|---------------|-------|------------------------------------|
| `scanf`    | No            | Risk  | `scanf("%s", str)`                 |
| `fgets`    | Yes           | Safe  | `fgets(str, size, stdin)`          |
| `gets`     | Yes           | No!   | **Never use** — buffer overflow    |

---

## 6.11 String Functions (string.h)

Include `#include <string.h>` to use these.

| Function      | Description                   | Example                         |
|--------------|-------------------------------|---------------------------------|
| `strlen(s)`  | Length of string              | `strlen("Hello")` → `5`        |
| `strcpy(d,s)`| Copy s into d                | `strcpy(dest, "Hi")`           |
| `strcat(d,s)`| Append s to d                | `strcat(str, " World")`        |
| `strcmp(a,b)` | Compare two strings           | `strcmp("abc","abd")` → `-1`   |
| `strrev(s)`  | Reverse string (non-standard) | —                              |
| `strchr(s,c)`| Find first occurrence of char | `strchr("hello",'l')` → `"llo"`|
| `strstr(a,b)`| Find substring                | `strstr("hello","ell")` → `"ello"`|

### Examples

```c
#include <stdio.h>
#include <string.h>

int main() {
    // strlen — length
    char str[] = "Hello";
    printf("Length: %zu\n", strlen(str));   // 5
    
    // strcpy — copy
    char dest[20];
    strcpy(dest, "World");
    printf("Copied: %s\n", dest);           // World
    
    // strcat — concatenate
    char greeting[50] = "Hello";
    strcat(greeting, " World!");
    printf("Concatenated: %s\n", greeting); // Hello World!
    
    // strcmp — compare
    printf("Compare: %d\n", strcmp("abc", "abc"));   // 0 (equal)
    printf("Compare: %d\n", strcmp("abc", "abd"));   // negative
    printf("Compare: %d\n", strcmp("abd", "abc"));   // positive
    
    return 0;
}
```

### strcmp Return Values

| Return Value | Meaning          |
|-------------|-------------------|
| `0`         | Strings are equal |
| `< 0`       | First < Second   |
| `> 0`       | First > Second   |

---

## 6.12 String Manual Operations

### Find Length Without strlen

```c
#include <stdio.h>

int main() {
    char str[] = "Programming";
    int len = 0;
    
    while (str[len] != '\0') {
        len++;
    }
    
    printf("Length = %d\n", len);   // 11
    return 0;
}
```

### Reverse a String

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str[] = "Hello";
    int len = strlen(str);
    
    for (int i = 0; i < len / 2; i++) {
        char temp = str[i];
        str[i] = str[len - 1 - i];
        str[len - 1 - i] = temp;
    }
    
    printf("Reversed: %s\n", str);   // olleH
    return 0;
}
```

### Check Palindrome

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str[] = "madam";
    int len = strlen(str);
    int isPalindrome = 1;
    
    for (int i = 0; i < len / 2; i++) {
        if (str[i] != str[len - 1 - i]) {
            isPalindrome = 0;
            break;
        }
    }
    
    if (isPalindrome)
        printf("\"%s\" is a palindrome.\n", str);
    else
        printf("\"%s\" is not a palindrome.\n", str);
    
    return 0;
}
```

---

## 6.13 Array of Strings

```c
#include <stdio.h>

int main() {
    // Array of strings (2D char array)
    char fruits[3][20] = {
        "Apple",
        "Banana",
        "Cherry"
    };
    
    for (int i = 0; i < 3; i++) {
        printf("Fruit %d: %s\n", i + 1, fruits[i]);
    }
    
    return 0;
}
```

**Output:**
```
Fruit 1: Apple
Fruit 2: Banana
Fruit 3: Cherry
```

---

## Summary

```c
// Arrays
int arr[5] = {1, 2, 3, 4, 5};
arr[0];                         // Access (index starts at 0)
sizeof(arr) / sizeof(arr[0]);   // Array size trick

// 2D Arrays
int matrix[3][4];
matrix[row][col];

// Strings
char str[] = "Hello";           // Auto-includes \0
strlen(str);                    // Length
strcpy(dest, src);              // Copy
strcat(dest, src);              // Concatenate
strcmp(s1, s2);                  // Compare
fgets(str, size, stdin);        // Safe input
```

---

[← Previous: Chapter 5 — Functions](05_Functions.md) | [Next: Chapter 7 — Pointers →](07_Pointers.md)
