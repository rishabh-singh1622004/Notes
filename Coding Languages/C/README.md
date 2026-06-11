# C Programming — Complete Notes

> A beginner-friendly guide covering all C concepts from scratch with examples and diagrams.

---

## Table of Contents

### [Chapter 1: Introduction & Setup](01_Introduction_and_Setup.md)
- What is C? History & Uses
- How a C Program Works (Compilation Process)
- Setting Up the Environment (GCC)
- Your First C Program — Hello World
- Structure of a C Program
- Comments & Escape Sequences
- Keywords in C

### [Chapter 2: Data Types & Variables](02_Data_Types_and_Variables.md)
- What is a Variable?
- Primary Data Types — int, float, double, char
- Integer Types in Detail (short, long, unsigned)
- Float vs Double (Precision)
- sizeof Operator
- Constants — const & #define
- Type Conversion & Casting
- Input with scanf & Format Specifiers

### [Chapter 3: Operators](03_Operators.md)
- Arithmetic Operators (+, -, *, /, %)
- Increment & Decrement (++, --)
- Relational/Comparison Operators
- Logical Operators (&&, ||, !)
- Assignment Operators (+=, -=, etc.)
- Bitwise Operators (&, |, ^, ~, <<, >>)
- Ternary Operator (? :)
- Operator Precedence Table

### [Chapter 4: Control Flow](04_Control_Flow.md)
- if, if-else, else-if Ladder
- Nested if
- switch Statement (with Fall-Through)
- for Loop
- while Loop
- do-while Loop
- Nested Loops & Pattern Printing
- break, continue, goto
- Infinite Loops
- Practical: Factorial, Fibonacci, Prime Check

### [Chapter 5: Functions](05_Functions.md)
- What is a Function? Why Use Them?
- Function Declaration, Definition & Calling
- Parameters — Actual vs Formal
- Pass by Value
- Return Statement
- Scope — Local vs Global Variables
- Static Variables
- Recursion (Factorial, Fibonacci)
- Common Library Functions (math.h, stdlib.h)
- Practical: Calculator Program

### [Chapter 6: Arrays & Strings](06_Arrays_and_Strings.md)
- What is an Array?
- Declaring, Initializing & Accessing Arrays
- Array Input & Common Operations (Sum, Max, Min, Reverse)
- Passing Arrays to Functions
- Bubble Sort
- 2D Arrays (Matrices)
- Strings in C (char arrays with \0)
- String Input — scanf vs fgets
- String Functions (strlen, strcpy, strcat, strcmp)
- Manual String Operations (Reverse, Palindrome)
- Array of Strings

### [Chapter 7: Pointers](07_Pointers.md)
- What is a Pointer? (& and * operators)
- Pointer Types & NULL Pointer
- Pointer Arithmetic
- Pointers and Arrays
- Pass by Reference (Swap Example)
- Pointer to Pointer (Double Pointer)
- Pointers and Strings
- Array of Pointers
- Function Pointers
- Common Pointer Mistakes

### [Chapter 8: Structures, Unions & Enums](08_Structures_and_Unions.md)
- What is a Structure?
- Defining, Declaring & Accessing Members
- Array of Structures
- Structures and Functions (. vs -> operator)
- Nested Structures
- typedef
- Unions (Shared Memory)
- struct vs union
- Enumerations (enum)
- Bit Fields

### [Chapter 9: Dynamic Memory & File I/O](09_Dynamic_Memory_and_File_IO.md)
- Stack vs Heap Memory
- malloc(), calloc(), realloc(), free()
- Memory Leaks & Common Mistakes
- File Opening Modes (r, w, a, rb, wb)
- Writing — fprintf, fputs, fputc
- Reading — fscanf, fgets, fgetc
- Appending to Files
- File Position — fseek, ftell, rewind
- Binary File I/O — fread, fwrite
- Error Handling in Files
- Practical: Student Record System

### [Chapter 10: Preprocessor & Advanced Topics](10_Preprocessor_and_Advanced.md)
- #include — Header Files
- #define — Macros (Simple & Function-like)
- Conditional Compilation (#ifdef, #ifndef, #if)
- Header Guards
- Predefined Macros (__FILE__, __LINE__, etc.)
- Storage Classes (auto, register, static, extern)
- Command Line Arguments (argc, argv)
- Variable Arguments (stdarg.h)
- Type Qualifiers (const, volatile, restrict)
- Creating Header Files (Multi-file Programs)
- Linked List Introduction
- Error Handling Patterns
- Best Practices

---

## Quick Reference Card

```c
// ─── Data Types ───────────────────────────
int a = 10;    float b = 3.14;    char c = 'A';    double d = 3.14159;

// ─── Input/Output ─────────────────────────
printf("Value: %d\n", a);        scanf("%d", &a);

// ─── Control Flow ─────────────────────────
if (a > 0) { } else { }
for (int i = 0; i < n; i++) { }
while (condition) { }
switch (x) { case 1: break; default: break; }

// ─── Functions ────────────────────────────
int add(int a, int b) { return a + b; }

// ─── Arrays ───────────────────────────────
int arr[5] = {1, 2, 3, 4, 5};      arr[0];

// ─── Strings ──────────────────────────────
char str[] = "Hello";    strlen(str);    strcmp(s1, s2);

// ─── Pointers ─────────────────────────────
int *ptr = &a;    *ptr = 100;    ptr++;

// ─── Structures ───────────────────────────
struct Point { int x, y; };    struct Point p = {10, 20};

// ─── Dynamic Memory ──────────────────────
int *p = (int *)malloc(n * sizeof(int));    free(p);

// ─── File I/O ─────────────────────────────
FILE *fp = fopen("file.txt", "r");    fclose(fp);
```

---

> **Happy Coding!** Start from Chapter 1 and work your way through. Practice each example by typing it out and running it yourself.
