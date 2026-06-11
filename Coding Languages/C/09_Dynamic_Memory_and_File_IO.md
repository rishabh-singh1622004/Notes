# Chapter 9: Dynamic Memory Allocation & File I/O

---

## Part 1: Dynamic Memory Allocation

---

## 9.1 What is Dynamic Memory?

In C, memory can be allocated in two ways:

```mermaid
flowchart TB
    A[Memory Allocation] --> B[Static / Stack]
    A --> C[Dynamic / Heap]
    B --> B1["Fixed size at compile time"]
    B --> B2["int arr[100];"]
    B --> B3["Automatically freed"]
    C --> C1["Size decided at runtime"]
    C --> C2["malloc, calloc, realloc"]
    C --> C3["Must free manually"]
```

| Feature       | Stack (Static)          | Heap (Dynamic)           |
|--------------|-------------------------|--------------------------|
| Size          | Fixed at compile time   | Decided at runtime       |
| Allocation    | Automatic               | Manual (`malloc`)        |
| Deallocation  | Automatic (scope ends)  | Manual (`free`)          |
| Speed         | Faster                  | Slower                   |
| Size limit    | Small (few MB)          | Large (GBs available)    |

---

## 9.2 Memory Layout of a C Program

```mermaid
flowchart TB
    subgraph "Memory Layout (Low → High)"
        A["Code/Text Segment\n(Program instructions)"]
        B["Data Segment\n(Global/Static variables)"]
        C["Heap ↓\n(Dynamic allocation grows down)"]
        D["...\n(Free space)"]
        E["Stack ↑\n(Local variables grows up)"]
    end
    A --> B --> C --> D --> E
```

---

## 9.3 malloc() — Memory Allocation

Allocates a block of memory and returns a pointer. Memory is **not initialized** (contains garbage values).

```c
void *malloc(size_t size);   // Returns pointer or NULL on failure
```

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int n;
    printf("How many numbers? ");
    scanf("%d", &n);
    
    // Allocate memory for n integers
    int *arr = (int *)malloc(n * sizeof(int));
    
    // Always check if malloc succeeded
    if (arr == NULL) {
        printf("Memory allocation failed!\n");
        return 1;
    }
    
    // Use the memory
    printf("Enter %d numbers:\n", n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }
    
    printf("You entered: ");
    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");
    
    // Free memory when done
    free(arr);
    arr = NULL;   // Good practice: avoid dangling pointer
    
    return 0;
}
```

---

## 9.4 calloc() — Contiguous Allocation

Like `malloc`, but **initializes all bytes to zero** and takes two parameters.

```c
void *calloc(size_t count, size_t size);
```

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    // Allocate 5 integers, all initialized to 0
    int *arr = (int *)calloc(5, sizeof(int));
    
    if (arr == NULL) {
        printf("Memory allocation failed!\n");
        return 1;
    }
    
    // All values are 0
    printf("Initial values: ");
    for (int i = 0; i < 5; i++) {
        printf("%d ", arr[i]);   // 0 0 0 0 0
    }
    printf("\n");
    
    free(arr);
    return 0;
}
```

### malloc vs calloc

| Feature     | `malloc`                    | `calloc`                    |
|------------|-----------------------------|-----------------------------|
| Parameters  | `malloc(total_bytes)`       | `calloc(count, each_size)`  |
| Initialization | Not initialized (garbage)| Initialized to 0            |
| Speed       | Slightly faster             | Slightly slower             |

---

## 9.5 realloc() — Resize Memory

Changes the size of previously allocated memory.

```c
void *realloc(void *ptr, size_t new_size);
```

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    // Start with 3 elements
    int *arr = (int *)malloc(3 * sizeof(int));
    arr[0] = 10; arr[1] = 20; arr[2] = 30;
    
    printf("Original (3 elements): ");
    for (int i = 0; i < 3; i++) printf("%d ", arr[i]);
    printf("\n");
    
    // Expand to 5 elements
    int *temp = (int *)realloc(arr, 5 * sizeof(int));
    if (temp == NULL) {
        printf("Reallocation failed!\n");
        free(arr);
        return 1;
    }
    arr = temp;
    
    arr[3] = 40; arr[4] = 50;
    
    printf("Expanded (5 elements): ");
    for (int i = 0; i < 5; i++) printf("%d ", arr[i]);
    printf("\n");
    
    free(arr);
    return 0;
}
```

**Output:**
```
Original (3 elements): 10 20 30
Expanded (5 elements): 10 20 30 40 50
```

---

## 9.6 free() — Release Memory

Always free dynamically allocated memory when you're done. Otherwise, you get a **memory leak**.

```c
free(ptr);      // Releases the memory
ptr = NULL;     // Prevents dangling pointer
```

### Memory Leak Example

```c
// ❌ BAD: Memory leak — allocated but never freed
void leakyFunction() {
    int *data = (int *)malloc(100 * sizeof(int));
    // ... use data ...
    // forgot free(data)!  Memory is lost forever
}

// ✅ GOOD: Proper cleanup
void goodFunction() {
    int *data = (int *)malloc(100 * sizeof(int));
    if (data == NULL) return;
    // ... use data ...
    free(data);
    data = NULL;
}
```

### Common Memory Mistakes

| Mistake                | Problem                    | Prevention                    |
|-----------------------|----------------------------|-------------------------------|
| Forget to `free()`    | Memory leak                | Always pair `malloc` with `free` |
| Use after `free()`    | Dangling pointer           | Set pointer to `NULL`         |
| `free()` twice        | Undefined behavior         | Set to `NULL` after free      |
| Wrong `free()` target | Crash                      | Only free malloc'd memory     |

---

## 9.7 Dynamic Memory Summary

```mermaid
flowchart LR
    A["malloc(size)"] -->|"Allocate"| B["Memory Block"]
    C["calloc(n, size)"] -->|"Allocate + Zero"| B
    B -->|"Resize"| D["realloc(ptr, new_size)"]
    B -->|"Release"| E["free(ptr)"]
```

---

## Part 2: File Input/Output

---

## 9.8 What is File I/O?

File I/O lets your program **read from** and **write to** files, so data persists even after the program ends.

```mermaid
flowchart LR
    A[C Program] -->|"Write"| B["File\n(data.txt)"]
    B -->|"Read"| A
```

---

## 9.9 File Operations Overview

| Step    | Function          | Description              |
|---------|-------------------|--------------------------|
| Open    | `fopen()`         | Opens file, returns FILE*|
| Read    | `fscanf()`, `fgets()`, `fgetc()`, `fread()` | Read data |
| Write   | `fprintf()`, `fputs()`, `fputc()`, `fwrite()` | Write data |
| Close   | `fclose()`        | Closes the file          |

### File Opening Modes

| Mode   | Description                          | If File Doesn't Exist |
|--------|--------------------------------------|-----------------------|
| `"r"`  | Read only                            | Error (returns NULL)  |
| `"w"`  | Write only (overwrites existing)     | Creates new file      |
| `"a"`  | Append (adds to end)                 | Creates new file      |
| `"r+"` | Read + Write                         | Error                 |
| `"w+"` | Read + Write (overwrites)            | Creates new file      |
| `"a+"` | Read + Append                        | Creates new file      |
| `"rb"` | Read binary                          | Error                 |
| `"wb"` | Write binary                         | Creates new file      |

---

## 9.10 Writing to a File

```c
#include <stdio.h>

int main() {
    // Open file for writing
    FILE *fp = fopen("output.txt", "w");
    
    if (fp == NULL) {
        printf("Error opening file!\n");
        return 1;
    }
    
    // Write using fprintf (like printf but to file)
    fprintf(fp, "Hello, File!\n");
    fprintf(fp, "Name: Alice\n");
    fprintf(fp, "Age: %d\n", 20);
    
    // Write using fputs
    fputs("This is another line.\n", fp);
    
    // Write single character
    fputc('X', fp);
    fputc('\n', fp);
    
    fclose(fp);   // Always close!
    printf("File written successfully!\n");
    
    return 0;
}
```

**output.txt:**
```
Hello, File!
Name: Alice
Age: 20
This is another line.
X
```

---

## 9.11 Reading from a File

### Read Line by Line with fgets

```c
#include <stdio.h>

int main() {
    FILE *fp = fopen("output.txt", "r");
    
    if (fp == NULL) {
        printf("Error: File not found!\n");
        return 1;
    }
    
    char line[256];
    
    // Read line by line
    while (fgets(line, sizeof(line), fp) != NULL) {
        printf("%s", line);
    }
    
    fclose(fp);
    return 0;
}
```

### Read Formatted Data with fscanf

```c
#include <stdio.h>

int main() {
    FILE *fp = fopen("data.txt", "w");
    fprintf(fp, "Alice 95\nBob 82\nCharlie 78\n");
    fclose(fp);
    
    // Read it back
    fp = fopen("data.txt", "r");
    if (fp == NULL) return 1;
    
    char name[50];
    int marks;
    
    printf("%-15s %s\n", "Name", "Marks");
    while (fscanf(fp, "%s %d", name, &marks) == 2) {
        printf("%-15s %d\n", name, marks);
    }
    
    fclose(fp);
    return 0;
}
```

### Read Character by Character with fgetc

```c
#include <stdio.h>

int main() {
    FILE *fp = fopen("output.txt", "r");
    if (fp == NULL) return 1;
    
    int ch;   // Use int, not char (to detect EOF)
    while ((ch = fgetc(fp)) != EOF) {
        putchar(ch);
    }
    
    fclose(fp);
    return 0;
}
```

---

## 9.12 Append to a File

```c
#include <stdio.h>

int main() {
    FILE *fp = fopen("log.txt", "a");   // "a" = append mode
    
    if (fp == NULL) return 1;
    
    fprintf(fp, "New log entry added.\n");
    
    fclose(fp);
    printf("Appended to file!\n");
    
    return 0;
}
```

---

## 9.13 File Position Functions

| Function       | Description                          |
|---------------|--------------------------------------|
| `ftell(fp)`    | Returns current position in file     |
| `fseek(fp, offset, origin)` | Move to a specific position |
| `rewind(fp)`   | Move to the beginning of file        |

### fseek Origins

| Constant      | Meaning          |
|--------------|-------------------|
| `SEEK_SET`    | Beginning of file |
| `SEEK_CUR`    | Current position  |
| `SEEK_END`    | End of file       |

```c
#include <stdio.h>

int main() {
    FILE *fp = fopen("output.txt", "r");
    if (fp == NULL) return 1;
    
    // Move to position 7
    fseek(fp, 7, SEEK_SET);
    
    char ch = fgetc(fp);
    printf("Character at position 7: %c\n", ch);
    
    // Get current position
    printf("Current position: %ld\n", ftell(fp));
    
    // Go back to start
    rewind(fp);
    ch = fgetc(fp);
    printf("First character: %c\n", ch);
    
    fclose(fp);
    return 0;
}
```

---

## 9.14 Binary File I/O

For reading/writing structures, arrays, or raw data.

```c
#include <stdio.h>

struct Student {
    char name[50];
    int age;
    float gpa;
};

int main() {
    // Write binary
    struct Student students[] = {
        {"Alice", 20, 3.8},
        {"Bob", 21, 3.5},
        {"Charlie", 19, 3.9}
    };
    
    FILE *fp = fopen("students.dat", "wb");
    if (fp == NULL) return 1;
    
    fwrite(students, sizeof(struct Student), 3, fp);
    fclose(fp);
    printf("Written %zu bytes\n", 3 * sizeof(struct Student));
    
    // Read binary
    struct Student loaded[3];
    fp = fopen("students.dat", "rb");
    if (fp == NULL) return 1;
    
    fread(loaded, sizeof(struct Student), 3, fp);
    fclose(fp);
    
    printf("\nLoaded from binary file:\n");
    for (int i = 0; i < 3; i++) {
        printf("Name: %-10s Age: %d  GPA: %.1f\n",
               loaded[i].name, loaded[i].age, loaded[i].gpa);
    }
    
    return 0;
}
```

### fread / fwrite Syntax

```c
fwrite(data_ptr, element_size, count, file_ptr);
fread(data_ptr, element_size, count, file_ptr);
```

---

## 9.15 Error Handling in File Operations

```c
#include <stdio.h>
#include <errno.h>
#include <string.h>

int main() {
    FILE *fp = fopen("nonexistent.txt", "r");
    
    if (fp == NULL) {
        printf("Error: %s\n", strerror(errno));
        // Output: Error: No such file or directory
        return 1;
    }
    
    // Check for errors during read/write
    fprintf(fp, "test");
    if (ferror(fp)) {
        printf("Write error occurred!\n");
    }
    
    fclose(fp);
    return 0;
}
```

---

## 9.16 Practical Example: Student Record System

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char name[50];
    int rollNo;
    float marks;
} Student;

void addStudent(const char *filename) {
    FILE *fp = fopen(filename, "ab");
    if (fp == NULL) { printf("Error!\n"); return; }
    
    Student s;
    printf("Enter name: ");
    scanf("%s", s.name);
    printf("Enter roll no: ");
    scanf("%d", &s.rollNo);
    printf("Enter marks: ");
    scanf("%f", &s.marks);
    
    fwrite(&s, sizeof(Student), 1, fp);
    fclose(fp);
    printf("Student added!\n\n");
}

void displayAll(const char *filename) {
    FILE *fp = fopen(filename, "rb");
    if (fp == NULL) { printf("No records found.\n\n"); return; }
    
    Student s;
    printf("\n%-15s %-10s %s\n", "Name", "Roll No", "Marks");
    printf("%-15s %-10s %s\n", "----", "-------", "-----");
    
    while (fread(&s, sizeof(Student), 1, fp) == 1) {
        printf("%-15s %-10d %.1f\n", s.name, s.rollNo, s.marks);
    }
    printf("\n");
    
    fclose(fp);
}

int main() {
    const char *filename = "students.dat";
    int choice;
    
    do {
        printf("1. Add Student\n");
        printf("2. Display All\n");
        printf("3. Exit\n");
        printf("Choice: ");
        scanf("%d", &choice);
        
        switch (choice) {
            case 1: addStudent(filename); break;
            case 2: displayAll(filename); break;
            case 3: printf("Goodbye!\n"); break;
            default: printf("Invalid!\n");
        }
    } while (choice != 3);
    
    return 0;
}
```

---

## Summary

```c
// Dynamic Memory
int *p = (int *)malloc(n * sizeof(int));   // Allocate
int *p = (int *)calloc(n, sizeof(int));    // Allocate + zero
p = (int *)realloc(p, new_size);           // Resize
free(p); p = NULL;                          // Release

// File I/O
FILE *fp = fopen("file.txt", "w");   // Open
fprintf(fp, "text %d", val);          // Write
fscanf(fp, "%d", &val);               // Read
fgets(line, size, fp);                 // Read line
fclose(fp);                            // Close

// Binary
fwrite(ptr, size, count, fp);
fread(ptr, size, count, fp);

// Position
fseek(fp, offset, SEEK_SET);
ftell(fp);
rewind(fp);
```

---

[← Previous: Chapter 8 — Structures & Unions](08_Structures_and_Unions.md) | [Next: Chapter 10 — Preprocessor & Advanced Topics →](10_Preprocessor_and_Advanced.md)
