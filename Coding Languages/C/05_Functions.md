# Chapter 5: Functions

---

## 5.1 What is a Function?

A **function** is a reusable block of code that performs a specific task. Instead of writing the same code again and again, you put it in a function and call it whenever needed.

```mermaid
flowchart LR
    A[main] -->|call| B[add]
    B -->|return result| A
    A -->|call| C[greet]
    C -->|return| A
    A -->|call| D[multiply]
    D -->|return result| A
```

### Why Use Functions?

| Benefit         | Description                                      |
|----------------|--------------------------------------------------|
| **Reusability** | Write once, use many times                       |
| **Modularity**  | Break big problems into smaller pieces           |
| **Readability** | Code is easier to understand                     |
| **Debugging**   | Easier to find and fix bugs                      |
| **Teamwork**    | Different people can work on different functions  |

---

## 5.2 Types of Functions

```mermaid
flowchart TB
    A[Functions in C] --> B[Library Functions]
    A --> C[User-Defined Functions]
    B --> B1["printf() — stdio.h"]
    B --> B2["sqrt() — math.h"]
    B --> B3["strlen() — string.h"]
    C --> C1["add()"]
    C --> C2["greet()"]
    C --> C3["isPrime()"]
```

---

## 5.3 Function Syntax

```
return_type function_name(parameter1, parameter2, ...) {
    // function body
    return value;   // optional (required if return_type is not void)
}
```

### Parts of a Function

| Part           | Description                                   | Example           |
|---------------|-----------------------------------------------|--------------------|
| Return Type    | Type of value the function returns            | `int`, `void`      |
| Function Name  | Name used to call the function                | `add`, `greet`     |
| Parameters     | Inputs the function receives (optional)       | `int a, int b`     |
| Body           | Code inside `{ }`                             | `return a + b;`    |
| Return Value   | Value sent back to the caller                 | `return result;`   |

---

## 5.4 Simple Function Examples

### Function with No Parameters, No Return

```c
#include <stdio.h>

void greet() {
    printf("Hello, Welcome to C!\n");
}

int main() {
    greet();   // Call the function
    greet();   // Call again — reusable!
    return 0;
}
```

### Function with Parameters, No Return

```c
#include <stdio.h>

void printSum(int a, int b) {
    printf("%d + %d = %d\n", a, b, a + b);
}

int main() {
    printSum(3, 5);     // 3 + 5 = 8
    printSum(10, 20);   // 10 + 20 = 30
    return 0;
}
```

### Function with Parameters and Return Value

```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(10, 20);
    printf("Sum = %d\n", result);   // Sum = 30
    
    // Can use directly in printf
    printf("Sum = %d\n", add(5, 3)); // Sum = 8
    return 0;
}
```

---

## 5.5 Function Declaration (Prototype)

If you define a function **after** `main()`, you must **declare** it before `main()`.

```c
#include <stdio.h>

// Function Declaration (Prototype) — tells compiler about the function
int multiply(int a, int b);

int main() {
    printf("Product = %d\n", multiply(4, 5));   // 20
    return 0;
}

// Function Definition — actual code
int multiply(int a, int b) {
    return a * b;
}
```

> **Why declare?** The compiler reads top-to-bottom. Without a declaration, it won't know about functions defined later.

---

## 5.6 Function Call Flow

```mermaid
sequenceDiagram
    participant main
    participant add
    main->>add: Call add(10, 20)
    Note over add: a = 10, b = 20
    Note over add: Compute 10 + 20 = 30
    add-->>main: Return 30
    Note over main: result = 30
```

---

## 5.7 Parameters: Actual vs Formal

```c
int add(int x, int y) {   // x, y = Formal Parameters (in definition)
    return x + y;
}

int main() {
    int result = add(10, 20);  // 10, 20 = Actual Arguments (in call)
    return 0;
}
```

| Term                | Where           | Description                |
|--------------------|-----------------|----------------------------|
| Formal Parameters  | Function def    | Variables in `()`          |
| Actual Arguments   | Function call   | Values passed to function  |

---

## 5.8 Pass by Value

In C, arguments are passed **by value** — a **copy** is made. Changes inside the function **do NOT** affect the original.

```c
#include <stdio.h>

void changeValue(int x) {
    x = 100;   // Only changes the copy
    printf("Inside function: x = %d\n", x);
}

int main() {
    int num = 5;
    changeValue(num);
    printf("In main: num = %d\n", num);   // Still 5!
    return 0;
}
```

**Output:**
```
Inside function: x = 100
In main: num = 5
```

```mermaid
flowchart LR
    subgraph "main()"
        A["num = 5"]
    end
    subgraph "changeValue()"
        B["x = 5 (copy)"]
        C["x = 100"]
    end
    A -->|"copy"| B
    B --> C
    A -.->|"unchanged"| D["num = 5"]
```

> **To modify originals:** Use **pointers** (covered in Chapter 7).

---

## 5.9 Return Statement

- `return` sends a value back to the caller
- `void` functions don't need `return` (or use `return;` to exit early)
- A function can have **only one return value**

```c
#include <stdio.h>

// Return maximum of two numbers
int max(int a, int b) {
    if (a > b)
        return a;
    else
        return b;
}

// Return absolute value
int absolute(int n) {
    return (n < 0) ? -n : n;
}

int main() {
    printf("Max: %d\n", max(10, 25));           // 25
    printf("Absolute: %d\n", absolute(-15));     // 15
    return 0;
}
```

---

## 5.10 Scope of Variables

**Scope** defines where a variable can be accessed.

### Local Variables

Declared **inside** a function. Only accessible within that function.

```c
#include <stdio.h>

void func() {
    int x = 10;   // Local to func()
    printf("x = %d\n", x);
}

int main() {
    func();
    // printf("%d", x);  // ❌ ERROR: x not accessible here
    return 0;
}
```

### Global Variables

Declared **outside** all functions. Accessible everywhere.

```c
#include <stdio.h>

int count = 0;   // Global variable

void increment() {
    count++;
}

int main() {
    increment();
    increment();
    increment();
    printf("Count = %d\n", count);   // 3
    return 0;
}
```

### Scope Diagram

```mermaid
flowchart TB
    subgraph Global["Global Scope"]
        G["int count = 0"]
        subgraph Main["main()"]
            M["int a = 5 (local)"]
        end
        subgraph Func["increment()"]
            F["int b = 10 (local)"]
        end
    end
    G -->|"accessible in"| Main
    G -->|"accessible in"| Func
```

> **Tip:** Avoid global variables when possible. They make debugging harder.

---

## 5.11 Static Variables

A `static` local variable **keeps its value** between function calls (unlike regular local variables).

```c
#include <stdio.h>

void counter() {
    static int count = 0;   // Initialized only ONCE
    count++;
    printf("Count = %d\n", count);
}

int main() {
    counter();   // Count = 1
    counter();   // Count = 2
    counter();   // Count = 3
    return 0;
}
```

| Feature         | Regular Local       | Static Local            |
|----------------|---------------------|-------------------------|
| Lifetime        | Created/destroyed on each call | Lives for entire program |
| Initialization  | Every call          | Only once               |
| Scope           | Inside function     | Inside function         |
| Default value   | Garbage             | 0                       |

---

## 5.12 Recursion

A function that **calls itself**. Every recursive function needs a **base case** (stopping condition) to avoid infinite recursion.

```mermaid
flowchart TD
    A["factorial(4)"] --> B["4 × factorial(3)"]
    B --> C["3 × factorial(2)"]
    C --> D["2 × factorial(1)"]
    D --> E["return 1 ← base case"]
    E --> D2["return 2 × 1 = 2"]
    D2 --> C2["return 3 × 2 = 6"]
    C2 --> B2["return 4 × 6 = 24"]
```

### Factorial Using Recursion

```c
#include <stdio.h>

int factorial(int n) {
    // Base case
    if (n == 0 || n == 1)
        return 1;
    
    // Recursive case
    return n * factorial(n - 1);
}

int main() {
    printf("5! = %d\n", factorial(5));   // 120
    printf("0! = %d\n", factorial(0));   // 1
    return 0;
}
```

### Fibonacci Using Recursion

```c
#include <stdio.h>

int fibonacci(int n) {
    if (n == 0) return 0;
    if (n == 1) return 1;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
    printf("Fibonacci series: ");
    for (int i = 0; i < 10; i++) {
        printf("%d ", fibonacci(i));
    }
    printf("\n");
    return 0;
}
```

**Output:**
```
Fibonacci series: 0 1 1 2 3 5 8 13 21 34
```

### Recursion vs Iteration

| Feature        | Recursion                  | Iteration (Loops)        |
|---------------|---------------------------|--------------------------|
| Approach       | Function calls itself     | Uses loops               |
| Memory         | Uses more (stack frames)  | Uses less                |
| Speed          | Slower (function overhead)| Faster                   |
| Readability    | More elegant for some     | More straightforward     |
| Risk           | Stack overflow possible   | No stack overflow        |

---

## 5.13 Common Library Functions

### stdio.h — Input/Output

| Function     | Description                     |
|-------------|----------------------------------|
| `printf()`  | Print formatted output           |
| `scanf()`   | Read formatted input             |
| `getchar()` | Read single character            |
| `putchar()` | Print single character           |
| `gets()`    | Read string (unsafe, avoid)      |
| `puts()`    | Print string with newline        |

### math.h — Math Functions

```c
#include <stdio.h>
#include <math.h>

int main() {
    printf("sqrt(16) = %.2f\n", sqrt(16));      // 4.00
    printf("pow(2,3) = %.2f\n", pow(2, 3));     // 8.00
    printf("ceil(4.3) = %.2f\n", ceil(4.3));    // 5.00
    printf("floor(4.7) = %.2f\n", floor(4.7));  // 4.00
    printf("abs(-5) = %d\n", abs(-5));           // 5
    return 0;
}
```

> **Compile with:** `gcc program.c -o program -lm` (link math library on Linux)

### stdlib.h — General Utilities

| Function     | Description                  |
|-------------|-------------------------------|
| `abs()`     | Absolute value of int         |
| `atoi()`    | String to int                 |
| `atof()`    | String to float               |
| `rand()`    | Random number                 |
| `exit()`    | Exit program                  |
| `malloc()`  | Allocate memory               |

---

## 5.14 Practical Example: Calculator

```c
#include <stdio.h>

float add(float a, float b)      { return a + b; }
float subtract(float a, float b) { return a - b; }
float multiply(float a, float b) { return a * b; }
float divide(float a, float b) {
    if (b == 0) {
        printf("Error: Division by zero!\n");
        return 0;
    }
    return a / b;
}

int main() {
    float a, b;
    char op;
    
    printf("Enter expression (e.g., 5 + 3): ");
    scanf("%f %c %f", &a, &op, &b);
    
    float result;
    switch (op) {
        case '+': result = add(a, b); break;
        case '-': result = subtract(a, b); break;
        case '*': result = multiply(a, b); break;
        case '/': result = divide(a, b); break;
        default:
            printf("Invalid operator!\n");
            return 1;
    }
    
    printf("%.2f %c %.2f = %.2f\n", a, op, b, result);
    return 0;
}
```

---

## Summary

```c
// Function definition
return_type name(params) { body; return value; }

// Function types
void greet()              { }   // No params, no return
void print(int x)         { }   // With params, no return
int add(int a, int b)     { return a + b; }  // With params & return

// Key concepts
// Pass by value — copies are passed
// Scope — local vs global
// static — retains value between calls
// Recursion — function calls itself (needs base case!)
```

---

[← Previous: Chapter 4 — Control Flow](04_Control_Flow.md) | [Next: Chapter 6 — Arrays & Strings →](06_Arrays_and_Strings.md)
