# Chapter 1: Introduction to C Programming

---

## 1.1 What is C?

C is a **general-purpose programming language** developed by **Dennis Ritchie** in **1972** at Bell Labs. It is one of the most widely used programming languages of all time and serves as the foundation for many modern languages like C++, Java, and Python.

### Why Learn C?

- **Foundation of programming** — Understanding C helps you learn other languages easily
- **Fast & Efficient** — C programs run very close to the hardware
- **Widely Used** — Operating systems (Linux, Windows), databases, embedded systems are built in C
- **Portable** — C programs can run on different machines with little or no modification

### Where is C Used?

```mermaid
mindmap
  root((C Language))
    Operating Systems
      Linux Kernel
      Windows
    Embedded Systems
      Microcontrollers
      IoT Devices
    Databases
      MySQL
      PostgreSQL
    Compilers
      GCC
      Clang
    Game Engines
    System Software
```

---

## 1.2 How C Program Works

```mermaid
flowchart LR
    A[Write Code\n.c file] --> B[Preprocessor\nHandles #include, #define]
    B --> C[Compiler\nConverts to Assembly]
    C --> D[Assembler\nConverts to Object Code]
    D --> E[Linker\nLinks Libraries]
    E --> F[Executable\n.exe file]
```

| Stage        | What Happens                                      | Output          |
|--------------|---------------------------------------------------|-----------------|
| Preprocessor | Processes directives like `#include`, `#define`   | Expanded source |
| Compiler     | Converts C code to assembly language              | `.s` file       |
| Assembler    | Converts assembly to machine code                 | `.o` file       |
| Linker       | Combines object files and libraries               | `.exe` file     |

---

## 1.3 Setting Up C Environment

### Option 1: GCC (Recommended)
1. **Windows**: Install [MinGW](https://www.mingw-w64.org/) or use WSL
2. **Mac**: Install Xcode Command Line Tools — `xcode-select --install`
3. **Linux**: Run `sudo apt install gcc` (Ubuntu/Debian)

### Option 2: Online Compilers
- [OnlineGDB](https://www.onlinegdb.com/)
- [Replit](https://replit.com/)

### Verify Installation
```bash
gcc --version
```

---

## 1.4 Your First C Program

```c
#include <stdio.h>

int main() {
    printf("Hello, World!\n");
    return 0;
}
```

### Line-by-Line Explanation

| Line | Code                    | Explanation                                                    |
|------|-------------------------|----------------------------------------------------------------|
| 1    | `#include <stdio.h>`   | Includes Standard Input/Output library (needed for `printf`)   |
| 2    | `int main()`           | Main function — every C program starts here                    |
| 3    | `{`                    | Opening brace — start of function body                         |
| 4    | `printf("Hello...\n")` | Prints text to screen. `\n` adds a new line                    |
| 5    | `return 0;`            | Returns 0 to OS meaning "program ran successfully"             |
| 6    | `}`                    | Closing brace — end of function body                           |

### How to Compile and Run

```bash
# Step 1: Compile
gcc hello.c -o hello

# Step 2: Run
./hello        # Linux/Mac
hello.exe      # Windows
```

---

## 1.5 Structure of a C Program

```mermaid
flowchart TB
    A["Preprocessor Directives<br/>#include, #define"] --> B["Global Declarations<br/>Global variables, constants"]
    B --> C["main() Function<br/>Program starts here"]
    C --> D["User-Defined Functions<br/>Custom functions"]
```

```c
// 1. Preprocessor Directives
#include <stdio.h>
#define PI 3.14

// 2. Global Declarations
int globalVar = 100;

// 3. Function Declaration (Prototype)
void greet();

// 4. Main Function
int main() {
    printf("Global Variable: %d\n", globalVar);
    greet();
    return 0;
}

// 5. Function Definition
void greet() {
    printf("Hello from greet function!\n");
}
```

**Output:**
```
Global Variable: 100
Hello from greet function!
```

---

## 1.6 Comments in C

Comments are notes in code that the compiler ignores. They help explain code.

```c
#include <stdio.h>

int main() {
    // This is a single-line comment

    /*
       This is a
       multi-line comment
    */

    printf("Comments are ignored by compiler\n");
    return 0;
}
```

| Type         | Syntax            | Use Case                          |
|--------------|-------------------|-----------------------------------|
| Single-line  | `// comment`      | Short notes on one line           |
| Multi-line   | `/* comment */`   | Longer explanations, disable code |

---

## 1.7 Escape Sequences

Special characters used inside strings:

| Escape Sequence | Meaning          | Example Output     |
|-----------------|------------------|--------------------|
| `\n`            | New line         | Goes to next line  |
| `\t`            | Tab              | Adds a tab space   |
| `\\`            | Backslash        | Prints `\`         |
| `\"`            | Double quote     | Prints `"`         |
| `\'`            | Single quote     | Prints `'`         |
| `\0`            | Null character   | End of string      |
| `\a`            | Alert/Bell       | Beep sound         |

```c
#include <stdio.h>

int main() {
    printf("Line 1\nLine 2\n");
    printf("Name:\tJohn\n");
    printf("She said \"Hello\"\n");
    printf("Path: C:\\Users\\Notes\n");
    return 0;
}
```

**Output:**
```
Line 1
Line 2
Name:   John
She said "Hello"
Path: C:\Users\Notes
```

---

## 1.8 Keywords in C

C has **32 reserved keywords** that cannot be used as variable names:

| | | | |
|---|---|---|---|
| `auto` | `break` | `case` | `char` |
| `const` | `continue` | `default` | `do` |
| `double` | `else` | `enum` | `extern` |
| `float` | `for` | `goto` | `if` |
| `int` | `long` | `register` | `return` |
| `short` | `signed` | `sizeof` | `static` |
| `struct` | `switch` | `typedef` | `union` |
| `unsigned` | `void` | `volatile` | `while` |

---

## Summary

```mermaid
flowchart TB
    A[C Basics] --> B[Include Libraries]
    A --> C[main function]
    A --> D[printf for output]
    A --> E[Compile with gcc]
    A --> F[Comments for notes]
    A --> G[Escape sequences]
```

> **Key Takeaway:** Every C program must have a `main()` function. The `#include <stdio.h>` header is needed for input/output. Always compile before running.

---

[Next: Chapter 2 — Data Types and Variables →](02_Data_Types_and_Variables.md)
