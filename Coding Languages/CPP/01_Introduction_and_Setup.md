# Chapter 01 — Introduction & Setup

## What is C++?

C++ is a **general-purpose programming language** created by **Bjarne Stroustrup** in **1979** at Bell Labs. It is an extension of the C language with added features like **classes, objects, and other OOP concepts**.

C++ is used to build:
- Operating Systems (Windows, Linux)
- Game Engines (Unreal Engine)
- Browsers (Chrome, Firefox)
- Databases (MySQL)
- Embedded Systems & IoT

---

## Why Learn C++?

- **Fast & Efficient** — runs close to hardware (no interpreter/VM overhead)
- **Control over memory** — you decide when to allocate and free memory
- **Foundation** — helps you understand how computers really work
- **Versatile** — used in systems programming, game dev, competitive programming, and more

---

## How C++ Code Runs

```mermaid
flowchart LR
    A["Source Code\n(.cpp file)"] --> B["Preprocessor"]
    B --> C["Compiler"]
    C --> D["Object Code\n(.o / .obj)"]
    D --> E["Linker"]
    E --> F["Executable\n(.exe / a.out)"]
```

| Step | What Happens |
|------|-------------|
| **Preprocessor** | Processes `#include`, `#define`, etc. |
| **Compiler** | Converts C++ code into machine-level object code |
| **Linker** | Combines object files and libraries into one executable |

---

## Setting Up C++ on Your Computer

### Option 1 — Install g++ (Recommended)

**Windows:**
1. Download **MinGW** from [mingw-w64.org](https://www.mingw-w64.org/) or install via **MSYS2**
2. Add `bin` folder to your system **PATH**
3. Open terminal and verify:
   ```bash
   g++ --version
   ```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install g++
```

**Mac:**
```bash
xcode-select --install
```

### Option 2 — Use an Online Compiler
- [replit.com](https://replit.com)
- [onlinegdb.com](https://www.onlinegdb.com/)
- [cpp.sh](http://cpp.sh/)

### Option 3 — Use VS Code
1. Install **VS Code**
2. Install the **C/C++ extension** by Microsoft
3. Install **g++** (see above)
4. Create a `.cpp` file, write code, and run

---

## Your First C++ Program

```cpp
#include <iostream>     // Step 1: Include the input/output library
using namespace std;    // Step 2: Use the standard namespace

int main() {           // Step 3: Main function — program starts here
    cout << "Hello, World!" << endl;   // Step 4: Print to the screen
    return 0;          // Step 5: Return 0 means "program ran successfully"
}
```

### Output:
```
Hello, World!
```

---

## Breaking Down the First Program

### `#include <iostream>`
This is a **preprocessor directive**. It tells the compiler to include the **iostream** (Input/Output Stream) library so we can use `cout` and `cin`.

### `using namespace std;`
The `std` namespace contains all the standard library functions. Without this line, you'd have to write `std::cout` instead of just `cout`.

### `int main()`
Every C++ program **must** have a `main()` function. This is where the program starts executing.
- `int` means this function returns an integer.
- `return 0;` tells the OS the program ended successfully.

### `cout << "Hello, World!" << endl;`
- `cout` — **C**haracter **Out**put — prints text to the screen
- `<<` — the **insertion operator** — sends data to `cout`
- `endl` — inserts a **new line** and flushes the buffer

---

## Comments in C++

Comments are notes in your code that the compiler **ignores**. They help you (and others) understand the code.

```cpp
#include <iostream>
using namespace std;

int main() {
    // This is a single-line comment

    /*
       This is a
       multi-line comment
    */

    cout << "Comments are useful!" << endl;
    return 0;
}
```

| Type | Syntax | When to Use |
|------|--------|-------------|
| Single-line | `// comment` | Short notes on one line |
| Multi-line | `/* comment */` | Longer explanations |

---

## Basic Input and Output

### Output with `cout`

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "My name is Alex" << endl;
    cout << "I am " << 20 << " years old" << endl;
    return 0;
}
```

**Output:**
```
My name is Alex
I am 20 years old
```

### Input with `cin`

```cpp
#include <iostream>
using namespace std;

int main() {
    int age;
    cout << "Enter your age: ";
    cin >> age;      // >> is the extraction operator — reads input
    cout << "You are " << age << " years old!" << endl;
    return 0;
}
```

**Output:**
```
Enter your age: 25
You are 25 years old!
```

---

## Escape Sequences

Special characters you can use inside strings:

| Escape Sequence | Meaning |
|----------------|---------|
| `\n` | New line |
| `\t` | Tab space |
| `\\` | Backslash |
| `\"` | Double quote |
| `\'` | Single quote |

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Line 1\nLine 2" << endl;
    cout << "Name:\tAlex" << endl;
    cout << "She said \"Hello!\"" << endl;
    return 0;
}
```

**Output:**
```
Line 1
Line 2
Name:	Alex
She said "Hello!"
```

---

## How to Compile and Run

```bash
# Step 1: Write your code in a file called hello.cpp

# Step 2: Compile it
g++ -o hello hello.cpp

# Step 3: Run it
# On Windows:
hello.exe
# On Linux/Mac:
./hello
```

### Common Compile Flags

| Flag | Purpose |
|------|---------|
| `-o name` | Set the output file name |
| `-Wall` | Enable all warnings |
| `-std=c++17` | Use C++17 standard |
| `-g` | Include debug information |

---

## Structure of a C++ Program (Summary)

```mermaid
flowchart TD
    A["Preprocessor Directives\n#include, #define"] --> B["Namespace Declaration\nusing namespace std"]
    B --> C["Main Function\nint main()"]
    C --> D["Variable Declarations"]
    D --> E["Statements & Logic"]
    E --> F["return 0;"]
```

---

## Practice Exercises

1. **Print your name and age** using `cout`
2. **Take two numbers as input** and print their sum
3. **Print a pattern** using `\n` and `\t`:
   ```
   *
   * *
   * * *
   ```

---

[⬅️ Back to Index](README.md) | [Next: Variables & Data Types ➡️](02_Variables_and_Data_Types.md)
