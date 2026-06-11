# Chapter 05 — Functions

## What is a Function?

A **function** is a reusable block of code that performs a specific task. Instead of writing the same code again and again, you put it in a function and **call** it whenever needed.

```mermaid
flowchart LR
    A["main()"] -->|"calls"| B["greet()"]
    B -->|"returns"| A
    A -->|"calls"| C["add(3, 5)"]
    C -->|"returns 8"| A
```

### Benefits:
- **Reusability** — write once, use many times
- **Readability** — code is organized and easier to understand
- **Debugging** — easier to find and fix bugs in small pieces

---

## Function Syntax

```cpp
return_type function_name(parameter1, parameter2, ...) {
    // function body
    return value;  // optional (for void functions)
}
```

---

## 1. Simple Function (No Parameters, No Return)

```cpp
#include <iostream>
using namespace std;

// Function definition
void greet() {
    cout << "Hello! Welcome to C++!" << endl;
}

int main() {
    greet();    // Function call
    greet();    // Call it again
    return 0;
}
```

**Output:**
```
Hello! Welcome to C++!
Hello! Welcome to C++!
```

- `void` means the function **returns nothing**

---

## 2. Function with Parameters

Parameters let you **pass data** into a function.

```cpp
#include <iostream>
using namespace std;

void greetUser(string name) {
    cout << "Hello, " << name << "!" << endl;
}

int main() {
    greetUser("Alice");
    greetUser("Bob");
    return 0;
}
```

**Output:**
```
Hello, Alice!
Hello, Bob!
```

- `name` is a **parameter** (in the function definition)
- `"Alice"` is an **argument** (the actual value passed)

---

## 3. Function with Return Value

```cpp
#include <iostream>
using namespace std;

int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(10, 20);
    cout << "Sum = " << result << endl;   // 30

    // You can also use it directly
    cout << "Sum = " << add(5, 3) << endl;  // 8

    return 0;
}
```

---

## 4. Function Declaration (Prototype)

You can **declare** a function before `main()` and **define** it later. This is useful when you want to keep `main()` at the top.

```cpp
#include <iostream>
using namespace std;

// Declaration (prototype) — tells the compiler the function exists
int multiply(int a, int b);

int main() {
    cout << multiply(4, 5) << endl;   // 20
    return 0;
}

// Definition — the actual code
int multiply(int a, int b) {
    return a * b;
}
```

---

## 5. Default Parameters

You can give parameters **default values**. If no argument is passed, the default is used.

```cpp
#include <iostream>
using namespace std;

void printMessage(string msg = "Hello, World!") {
    cout << msg << endl;
}

int power(int base, int exp = 2) {
    int result = 1;
    for (int i = 0; i < exp; i++) {
        result *= base;
    }
    return result;
}

int main() {
    printMessage();             // Hello, World!
    printMessage("Hi there!");  // Hi there!

    cout << power(5) << endl;      // 25 (5^2, default exp=2)
    cout << power(2, 10) << endl;  // 1024 (2^10)

    return 0;
}
```

> **Rule:** Default parameters must be at the **end** of the parameter list.

---

## 6. Function Overloading

Multiple functions can have the **same name** but **different parameters** (different number or types).

```cpp
#include <iostream>
using namespace std;

int add(int a, int b) {
    return a + b;
}

double add(double a, double b) {
    return a + b;
}

int add(int a, int b, int c) {
    return a + b + c;
}

int main() {
    cout << add(3, 4) << endl;         // calls int version → 7
    cout << add(3.5, 2.5) << endl;     // calls double version → 6
    cout << add(1, 2, 3) << endl;      // calls 3-param version → 6
    return 0;
}
```

The compiler picks the right function based on the **arguments you pass**. This is called **compile-time polymorphism**.

---

## 7. Pass by Value vs Pass by Reference

### Pass by Value (Default)
A **copy** of the argument is made. Changes inside the function do NOT affect the original.

```cpp
#include <iostream>
using namespace std;

void changeValue(int x) {
    x = 100;   // only changes the local copy
}

int main() {
    int num = 5;
    changeValue(num);
    cout << num << endl;   // Still 5!
    return 0;
}
```

### Pass by Reference
The function gets the **actual variable** (via reference `&`). Changes inside the function DO affect the original.

```cpp
#include <iostream>
using namespace std;

void changeValue(int &x) {   // & means reference
    x = 100;
}

int main() {
    int num = 5;
    changeValue(num);
    cout << num << endl;   // 100 — changed!
    return 0;
}
```

```mermaid
flowchart LR
    subgraph "Pass by Value"
        A1["num = 5"] -->|"copy"| B1["x = 5\n(separate)"]
        B1 -->|"x = 100"| C1["num still 5"]
    end
    subgraph "Pass by Reference"
        A2["num = 5"] -->|"same address"| B2["x → num"]
        B2 -->|"x = 100"| C2["num is now 100"]
    end
```

### Practical Example: Swap Two Numbers

```cpp
#include <iostream>
using namespace std;

void swap(int &a, int &b) {
    int temp = a;
    a = b;
    b = temp;
}

int main() {
    int x = 10, y = 20;
    cout << "Before: x=" << x << ", y=" << y << endl;

    swap(x, y);

    cout << "After:  x=" << x << ", y=" << y << endl;
    return 0;
}
```

**Output:**
```
Before: x=10, y=20
After:  x=20, y=10
```

---

## 8. Pass by Pointer

Similar to pass by reference, but using **pointers** (addresses).

```cpp
#include <iostream>
using namespace std;

void changeValue(int *ptr) {
    *ptr = 100;
}

int main() {
    int num = 5;
    changeValue(&num);       // pass the address
    cout << num << endl;     // 100
    return 0;
}
```

---

## 9. Inline Functions

Suggests the compiler to **replace the function call** with the actual code (for tiny functions). This avoids the overhead of a function call.

```cpp
#include <iostream>
using namespace std;

inline int square(int x) {
    return x * x;
}

int main() {
    cout << square(5) << endl;   // 25
    cout << square(9) << endl;   // 81
    return 0;
}
```

> **Note:** `inline` is a suggestion, not a command. The compiler may ignore it.

---

## 10. Recursive Functions

A function that **calls itself**. Every recursive function needs a **base case** to stop.

### Example: Factorial

$n! = n \times (n-1) \times (n-2) \times \ldots \times 1$

```cpp
#include <iostream>
using namespace std;

int factorial(int n) {
    if (n <= 1) return 1;      // Base case
    return n * factorial(n - 1); // Recursive call
}

int main() {
    cout << "5! = " << factorial(5) << endl;   // 120
    return 0;
}
```

### How Recursion Works

```mermaid
flowchart TD
    A["factorial(5)"] --> B["5 × factorial(4)"]
    B --> C["4 × factorial(3)"]
    C --> D["3 × factorial(2)"]
    D --> E["2 × factorial(1)"]
    E --> F["returns 1\n(base case)"]
    F -->|"1"| E
    E -->|"2"| D
    D -->|"6"| C
    C -->|"24"| B
    B -->|"120"| A
```

### Example: Fibonacci

```cpp
#include <iostream>
using namespace std;

int fibonacci(int n) {
    if (n <= 0) return 0;
    if (n == 1) return 1;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
    for (int i = 0; i < 10; i++) {
        cout << fibonacci(i) << " ";
    }
    // Output: 0 1 1 2 3 5 8 13 21 34
    return 0;
}
```

> **Warning:** Recursion can be slow for large inputs. Each call adds to the **call stack**. Too many calls cause a **stack overflow**.

---

## 11. Static Variables in Functions

A `static` variable **keeps its value** between function calls (it's not destroyed when the function ends).

```cpp
#include <iostream>
using namespace std;

void counter() {
    static int count = 0;   // initialized only once
    count++;
    cout << "Called " << count << " times" << endl;
}

int main() {
    counter();   // Called 1 times
    counter();   // Called 2 times
    counter();   // Called 3 times
    return 0;
}
```

---

## 12. `const` Parameters

Use `const` to prevent a function from modifying a parameter (especially useful with references to avoid accidental changes).

```cpp
#include <iostream>
using namespace std;

void printName(const string &name) {
    // name = "Bob";  // ❌ ERROR — cannot modify const reference
    cout << name << endl;
}

int main() {
    string myName = "Alice";
    printName(myName);
    return 0;
}
```

> **Best Practice:** Pass large objects by `const &` to avoid copying and prevent modification.

---

## Summary Table

| Feature | Example |
|---------|---------|
| No return, no params | `void greet()` |
| With return | `int add(int a, int b)` |
| Default params | `void print(string msg = "Hi")` |
| Overloading | Same name, different params |
| Pass by value | `void f(int x)` — copy |
| Pass by reference | `void f(int &x)` — original |
| Pass by pointer | `void f(int *x)` — address |
| Inline | `inline int square(int x)` |
| Recursive | Function calls itself |
| Static variable | Retains value across calls |

---

## Practice Exercises

1. Write a function to find the **maximum of three numbers**.
2. Write a **recursive function** to calculate the sum of digits of a number.
3. Create an **overloaded function** `area()` that calculates:
   - Area of a circle (1 parameter: radius)
   - Area of a rectangle (2 parameters: length, width)
   - Area of a triangle (2 parameters: base, height)
4. Write a function to check if a number is **palindrome** (e.g., 121, 12321).
5. Write a function to **reverse a string** using recursion.

---

[⬅️ Previous: Control Flow](04_Control_Flow.md) | [Next: Arrays & Strings ➡️](06_Arrays_and_Strings.md)
