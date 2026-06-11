# Chapter 03 — Operators

## What are Operators?

Operators are **symbols** that tell the compiler to perform specific **mathematical, logical, or other operations** on values (called operands).

```
result = a + b;
        ↑   ↑ ↑
     operand │ operand
          operator
```

---

## Types of Operators

```mermaid
flowchart TD
    A["C++ Operators"] --> B["Arithmetic"]
    A --> C["Assignment"]
    A --> D["Comparison / Relational"]
    A --> E["Logical"]
    A --> F["Bitwise"]
    A --> G["Unary"]
    A --> H["Ternary"]
    A --> I["Scope Resolution"]
```

---

## 1. Arithmetic Operators

Used for basic math operations.

| Operator | Name | Example | Result |
|----------|------|---------|--------|
| `+` | Addition | `5 + 3` | `8` |
| `-` | Subtraction | `5 - 3` | `2` |
| `*` | Multiplication | `5 * 3` | `15` |
| `/` | Division | `7 / 2` | `3` (integer division) |
| `%` | Modulus (remainder) | `7 % 2` | `1` |

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10, b = 3;

    cout << "a + b = " << a + b << endl;   // 13
    cout << "a - b = " << a - b << endl;   // 7
    cout << "a * b = " << a * b << endl;   // 30
    cout << "a / b = " << a / b << endl;   // 3 (not 3.33!)
    cout << "a % b = " << a % b << endl;   // 1

    // For decimal division, use double
    double x = 10.0, y = 3.0;
    cout << "x / y = " << x / y << endl;   // 3.33333

    return 0;
}
```

> **Important:** Integer division truncates the decimal part. `7 / 2 = 3`, not `3.5`. Use `double` for decimal results.

---

## 2. Assignment Operators

Used to **assign values** to variables.

| Operator | Example | Same As |
|----------|---------|---------|
| `=` | `a = 5` | `a = 5` |
| `+=` | `a += 3` | `a = a + 3` |
| `-=` | `a -= 3` | `a = a - 3` |
| `*=` | `a *= 3` | `a = a * 3` |
| `/=` | `a /= 3` | `a = a / 3` |
| `%=` | `a %= 3` | `a = a % 3` |

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10;

    a += 5;    // a = 10 + 5 = 15
    cout << "After a += 5: " << a << endl;

    a -= 3;    // a = 15 - 3 = 12
    cout << "After a -= 3: " << a << endl;

    a *= 2;    // a = 12 * 2 = 24
    cout << "After a *= 2: " << a << endl;

    a /= 4;    // a = 24 / 4 = 6
    cout << "After a /= 4: " << a << endl;

    a %= 4;    // a = 6 % 4 = 2
    cout << "After a %= 4: " << a << endl;

    return 0;
}
```

---

## 3. Comparison (Relational) Operators

Used to **compare two values**. The result is always `true` (1) or `false` (0).

| Operator | Name | Example | Result |
|----------|------|---------|--------|
| `==` | Equal to | `5 == 5` | `true` |
| `!=` | Not equal to | `5 != 3` | `true` |
| `>` | Greater than | `5 > 3` | `true` |
| `<` | Less than | `5 < 3` | `false` |
| `>=` | Greater than or equal | `5 >= 5` | `true` |
| `<=` | Less than or equal | `3 <= 5` | `true` |

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10, b = 20;

    cout << (a == b) << endl;   // 0 (false)
    cout << (a != b) << endl;   // 1 (true)
    cout << (a > b) << endl;    // 0 (false)
    cout << (a < b) << endl;    // 1 (true)
    cout << (a >= 10) << endl;  // 1 (true)
    cout << (a <= 5) << endl;   // 0 (false)

    return 0;
}
```

> **Common Mistake:** `=` is assignment, `==` is comparison. Don't mix them up!

---

## 4. Logical Operators

Used to combine **multiple conditions**.

| Operator | Name | Description | Example |
|----------|------|-------------|---------|
| `&&` | AND | True if **both** conditions are true | `(5 > 3) && (10 > 5)` → `true` |
| `\|\|` | OR | True if **at least one** condition is true | `(5 > 3) \|\| (10 < 5)` → `true` |
| `!` | NOT | **Reverses** the result | `!(5 > 3)` → `false` |

### Truth Table

| A | B | A && B | A \|\| B | !A |
|---|---|--------|----------|-----|
| true | true | true | true | false |
| true | false | false | true | false |
| false | true | false | true | true |
| false | false | false | false | true |

```cpp
#include <iostream>
using namespace std;

int main() {
    int age = 25;
    bool hasLicense = true;

    // AND — both must be true
    if (age >= 18 && hasLicense) {
        cout << "You can drive!" << endl;
    }

    // OR — at least one must be true
    int day = 6;
    if (day == 6 || day == 7) {
        cout << "It's the weekend!" << endl;
    }

    // NOT — reverses the condition
    bool isRaining = false;
    if (!isRaining) {
        cout << "No rain today!" << endl;
    }

    return 0;
}
```

---

## 5. Unary Operators

Operators that work on a **single operand**.

### Increment (`++`) and Decrement (`--`)

| Operator | Name | Example | Explanation |
|----------|------|---------|-------------|
| `++a` | Pre-increment | Increment first, then use | Value increases **before** use |
| `a++` | Post-increment | Use first, then increment | Value increases **after** use |
| `--a` | Pre-decrement | Decrement first, then use | Value decreases **before** use |
| `a--` | Post-decrement | Use first, then decrement | Value decreases **after** use |

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 5;

    cout << "a   = " << a << endl;     // 5
    cout << "a++ = " << a++ << endl;   // 5 (uses 5, THEN increments to 6)
    cout << "a   = " << a << endl;     // 6
    cout << "++a = " << ++a << endl;   // 7 (increments to 7, THEN uses 7)

    cout << "a-- = " << a-- << endl;   // 7 (uses 7, THEN decrements to 6)
    cout << "--a = " << --a << endl;   // 5 (decrements to 5, THEN uses 5)

    return 0;
}
```

### Visual Explanation

```mermaid
flowchart LR
    subgraph "Pre-increment (++a)"
        A1["a = 5"] --> A2["Increment → a = 6"] --> A3["Use → 6"]
    end
    subgraph "Post-increment (a++)"
        B1["a = 5"] --> B2["Use → 5"] --> B3["Increment → a = 6"]
    end
```

---

## 6. Bitwise Operators

Operate on individual **bits** (binary digits) of integers.

| Operator | Name | Example | Description |
|----------|------|---------|-------------|
| `&` | AND | `5 & 3` = `1` | Both bits must be 1 |
| `\|` | OR | `5 \| 3` = `7` | At least one bit is 1 |
| `^` | XOR | `5 ^ 3` = `6` | Exactly one bit is 1 |
| `~` | NOT | `~5` = `-6` | Flips all bits |
| `<<` | Left Shift | `5 << 1` = `10` | Shifts bits left (× 2) |
| `>>` | Right Shift | `5 >> 1` = `2` | Shifts bits right (÷ 2) |

### Example: Bitwise AND

```
  5 in binary:  0 1 0 1
  3 in binary:  0 0 1 1
  ────────────────────
  5 & 3:        0 0 0 1  →  1
```

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 5, b = 3;

    cout << "a & b  = " << (a & b) << endl;   // 1
    cout << "a | b  = " << (a | b) << endl;   // 7
    cout << "a ^ b  = " << (a ^ b) << endl;   // 6
    cout << "~a     = " << (~a) << endl;       // -6
    cout << "a << 1 = " << (a << 1) << endl;   // 10
    cout << "a >> 1 = " << (a >> 1) << endl;   // 2

    return 0;
}
```

---

## 7. Ternary Operator

A shortcut for `if-else` in one line.

**Syntax:**
```
condition ? value_if_true : value_if_false;
```

```cpp
#include <iostream>
using namespace std;

int main() {
    int age = 20;

    // Using ternary operator
    string result = (age >= 18) ? "Adult" : "Minor";
    cout << result << endl;   // Adult

    // Same thing with if-else (longer)
    // if (age >= 18) result = "Adult";
    // else result = "Minor";

    // Finding the larger of two numbers
    int a = 10, b = 20;
    int max = (a > b) ? a : b;
    cout << "Max = " << max << endl;   // 20

    return 0;
}
```

---

## 8. Scope Resolution Operator (`::`)

Used to access something from a **specific scope** — like a namespace or class.

```cpp
#include <iostream>

int value = 100;   // global variable

int main() {
    int value = 50;   // local variable

    std::cout << "Local:  " << value << std::endl;      // 50
    std::cout << "Global: " << ::value << std::endl;    // 100

    return 0;
}
```

---

## Operator Precedence (Order of Operations)

When multiple operators are in one expression, C++ follows **precedence rules** (like BODMAS in math).

| Priority | Operators | Direction |
|----------|-----------|-----------|
| 1 (highest) | `()` `[]` `->` `.` | Left to right |
| 2 | `!` `~` `++` `--` (unary) | Right to left |
| 3 | `*` `/` `%` | Left to right |
| 4 | `+` `-` | Left to right |
| 5 | `<<` `>>` | Left to right |
| 6 | `<` `<=` `>` `>=` | Left to right |
| 7 | `==` `!=` | Left to right |
| 8 | `&` | Left to right |
| 9 | `^` | Left to right |
| 10 | `\|` | Left to right |
| 11 | `&&` | Left to right |
| 12 | `\|\|` | Left to right |
| 13 | `?:` (ternary) | Right to left |
| 14 (lowest) | `=` `+=` `-=` etc. | Right to left |

> **Tip:** When in doubt, use **parentheses `()`** to make the order clear!

```cpp
int result = 2 + 3 * 4;     // 14, NOT 20 (multiplication first)
int result2 = (2 + 3) * 4;  // 20 (parentheses first)
```

---

## Practice Exercises

1. Write a program to check if a number is **even or odd** using the modulus operator.
2. **Swap two numbers** without using a third variable (hint: use XOR `^` or arithmetic).
3. Take marks of 5 subjects and calculate the **average** and **percentage**.
4. Use the ternary operator to find the **largest of three numbers**.
5. Write a program that uses **left shift** to multiply a number by 2, 4, and 8.

---

[⬅️ Previous: Variables & Data Types](02_Variables_and_Data_Types.md) | [Next: Control Flow ➡️](04_Control_Flow.md)
