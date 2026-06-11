# Chapter 3: Operators in C

---

## 3.1 What are Operators?

**Operators** are special symbols that perform operations on values (operands).

```
result = a + b;
        ↑   ↑
     operands
          ↑
       operator
```

```mermaid
flowchart TB
    A[C Operators] --> B[Arithmetic]
    A --> C[Relational]
    A --> D[Logical]
    A --> E[Bitwise]
    A --> F[Assignment]
    A --> G[Misc]
    G --> G1[Ternary]
    G --> G2[sizeof]
    G --> G3[Comma]
    G --> G4["& Address"]
    G --> G5["* Pointer"]
```

---

## 3.2 Arithmetic Operators

Perform basic math operations.

| Operator | Name           | Example   | Result |
|----------|----------------|-----------|--------|
| `+`      | Addition       | `5 + 3`   | `8`    |
| `-`      | Subtraction    | `5 - 3`   | `2`    |
| `*`      | Multiplication | `5 * 3`   | `15`   |
| `/`      | Division       | `5 / 3`   | `1`    |
| `%`      | Modulus (remainder) | `5 % 3` | `2`  |

```c
#include <stdio.h>

int main() {
    int a = 17, b = 5;
    
    printf("a + b = %d\n", a + b);   // 22
    printf("a - b = %d\n", a - b);   // 12
    printf("a * b = %d\n", a * b);   // 85
    printf("a / b = %d\n", a / b);   // 3  (integer division, no decimal)
    printf("a %% b = %d\n", a % b);  // 2  (remainder of 17/5)
    
    // For decimal division, use float
    float result = (float)a / b;
    printf("a / b = %.2f\n", result); // 3.40
    
    return 0;
}
```

> **Important:** When dividing two integers, the result is always an integer (decimal part is dropped). Use type casting to get decimal results.

---

## 3.3 Increment and Decrement Operators

| Operator | Name           | Explanation                              |
|----------|----------------|------------------------------------------|
| `++a`    | Pre-increment  | Increment first, then use the value      |
| `a++`    | Post-increment | Use the value first, then increment      |
| `--a`    | Pre-decrement  | Decrement first, then use the value      |
| `a--`    | Post-decrement | Use the value first, then decrement      |

```c
#include <stdio.h>

int main() {
    int a = 5;
    
    printf("a   = %d\n", a);      // 5
    printf("a++ = %d\n", a++);    // 5 (uses 5, THEN increments to 6)
    printf("a   = %d\n", a);      // 6
    printf("++a = %d\n", ++a);    // 7 (increments to 7, THEN uses 7)
    
    printf("\n");
    
    int b = 10;
    printf("b-- = %d\n", b--);    // 10
    printf("b   = %d\n", b);      // 9
    printf("--b = %d\n", --b);    // 8
    
    return 0;
}
```

```mermaid
flowchart LR
    subgraph "Post-increment: a++"
        A1["Use value (5)"] --> A2["Then increment (6)"]
    end
    subgraph "Pre-increment: ++a"
        B1["Increment first (6)"] --> B2["Then use value (6)"]
    end
```

---

## 3.4 Relational (Comparison) Operators

Compare two values. Result is always **1 (true)** or **0 (false)**.

| Operator | Meaning                | Example    | Result |
|----------|------------------------|------------|--------|
| `==`     | Equal to               | `5 == 5`   | `1`    |
| `!=`     | Not equal to           | `5 != 3`   | `1`    |
| `>`      | Greater than           | `5 > 3`    | `1`    |
| `<`      | Less than              | `5 < 3`    | `0`    |
| `>=`     | Greater than or equal  | `5 >= 5`   | `1`    |
| `<=`     | Less than or equal     | `5 <= 3`   | `0`    |

```c
#include <stdio.h>

int main() {
    int a = 10, b = 20;
    
    printf("a == b: %d\n", a == b);   // 0 (false)
    printf("a != b: %d\n", a != b);   // 1 (true)
    printf("a > b:  %d\n", a > b);    // 0 (false)
    printf("a < b:  %d\n", a < b);    // 1 (true)
    printf("a >= 10: %d\n", a >= 10); // 1 (true)
    printf("b <= 15: %d\n", b <= 15); // 0 (false)
    
    return 0;
}
```

> **Common Mistake:** `=` is assignment, `==` is comparison. Don't confuse them!

---

## 3.5 Logical Operators

Combine multiple conditions. Return **1 (true)** or **0 (false)**.

| Operator | Name | Meaning                            | Example              |
|----------|------|------------------------------------|----------------------|
| `&&`     | AND  | True if BOTH conditions are true   | `(5>3) && (10>7)` → 1 |
| `\|\|`  | OR   | True if EITHER condition is true   | `(5>3) \|\| (10<7)` → 1 |
| `!`      | NOT  | Reverses the condition             | `!(5>3)` → 0        |

### Truth Table

| A | B | A && B | A \|\| B | !A |
|---|---|--------|----------|----|
| 1 | 1 | 1      | 1        | 0  |
| 1 | 0 | 0      | 1        | 0  |
| 0 | 1 | 0      | 1        | 1  |
| 0 | 0 | 0      | 0        | 1  |

```c
#include <stdio.h>

int main() {
    int age = 25;
    int hasLicense = 1;  // 1 = true
    
    // AND: Both must be true
    if (age >= 18 && hasLicense) {
        printf("You can drive!\n");
    }
    
    // OR: At least one must be true
    int isWeekend = 0;
    int isHoliday = 1;
    if (isWeekend || isHoliday) {
        printf("No work today!\n");
    }
    
    // NOT: Reverses
    int isRaining = 0;
    if (!isRaining) {
        printf("Go outside!\n");
    }
    
    return 0;
}
```

**Output:**
```
You can drive!
No work today!
Go outside!
```

---

## 3.6 Assignment Operators

| Operator | Example   | Equivalent To | Description            |
|----------|-----------|---------------|------------------------|
| `=`      | `a = 5`   | —             | Assign value           |
| `+=`     | `a += 3`  | `a = a + 3`  | Add and assign         |
| `-=`     | `a -= 3`  | `a = a - 3`  | Subtract and assign    |
| `*=`     | `a *= 3`  | `a = a * 3`  | Multiply and assign    |
| `/=`     | `a /= 3`  | `a = a / 3`  | Divide and assign      |
| `%=`     | `a %= 3`  | `a = a % 3`  | Modulus and assign     |

```c
#include <stdio.h>

int main() {
    int a = 10;
    
    a += 5;   printf("a += 5  → %d\n", a);   // 15
    a -= 3;   printf("a -= 3  → %d\n", a);   // 12
    a *= 2;   printf("a *= 2  → %d\n", a);   // 24
    a /= 4;   printf("a /= 4  → %d\n", a);   // 6
    a %= 4;   printf("a %%= 4  → %d\n", a);  // 2
    
    return 0;
}
```

---

## 3.7 Bitwise Operators

Operate on individual **bits** (0s and 1s) of numbers.

| Operator | Name        | Example (5 & 3) | Binary Calculation      | Result |
|----------|-------------|------------------|------------------------|--------|
| `&`      | AND         | `5 & 3`          | `0101 & 0011 = 0001`  | `1`    |
| `\|`     | OR          | `5 \| 3`         | `0101 \| 0011 = 0111` | `7`    |
| `^`      | XOR         | `5 ^ 3`          | `0101 ^ 0011 = 0110`  | `6`    |
| `~`      | NOT         | `~5`             | `~0101 = 1010...`     | `-6`   |
| `<<`     | Left Shift  | `5 << 1`         | `0101 << 1 = 1010`    | `10`   |
| `>>`     | Right Shift | `5 >> 1`         | `0101 >> 1 = 0010`    | `2`    |

```c
#include <stdio.h>

int main() {
    int a = 5;   // Binary: 0101
    int b = 3;   // Binary: 0011
    
    printf("a & b  = %d\n", a & b);   // 1  (0001)
    printf("a | b  = %d\n", a | b);   // 7  (0111)
    printf("a ^ b  = %d\n", a ^ b);   // 6  (0110)
    printf("~a     = %d\n", ~a);      // -6
    printf("a << 1 = %d\n", a << 1);  // 10 (1010) — multiply by 2
    printf("a >> 1 = %d\n", a >> 1);  // 2  (0010) — divide by 2
    
    return 0;
}
```

> **Practical Use:** `<< 1` is a fast way to multiply by 2. `>> 1` is a fast way to divide by 2.

---

## 3.8 Ternary Operator (Conditional)

A shorthand for simple `if-else`.

### Syntax
```
condition ? value_if_true : value_if_false;
```

```c
#include <stdio.h>

int main() {
    int age = 20;
    
    // Using ternary operator
    char *status = (age >= 18) ? "Adult" : "Minor";
    printf("%s\n", status);   // Adult
    
    // Finding maximum of two numbers
    int a = 10, b = 25;
    int max = (a > b) ? a : b;
    printf("Max = %d\n", max);   // 25
    
    // Even or Odd
    int num = 7;
    printf("%d is %s\n", num, (num % 2 == 0) ? "Even" : "Odd");
    
    return 0;
}
```

---

## 3.9 Comma Operator

The **comma operator** evaluates multiple expressions, returning the value of the last one.

```c
#include <stdio.h>

int main() {
    int a, b, c;
    
    // Comma in declaration
    a = 1, b = 2, c = 3;
    
    // Comma operator returns last value
    int result = (a = 5, b = 10, a + b);
    printf("result = %d\n", result);   // 15
    
    return 0;
}
```

---

## 3.10 Operator Precedence

When multiple operators appear in one expression, **precedence** decides which runs first.

| Priority | Operator                    | Description            | Associativity |
|----------|----------------------------|------------------------|---------------|
| 1 (High) | `()` `[]` `->` `.`        | Parentheses, etc.      | Left to Right |
| 2        | `!` `~` `++` `--` `(type)` `sizeof` | Unary          | Right to Left |
| 3        | `*` `/` `%`                | Multiplication, etc.   | Left to Right |
| 4        | `+` `-`                    | Addition, Subtraction  | Left to Right |
| 5        | `<<` `>>`                  | Shift                  | Left to Right |
| 6        | `<` `<=` `>` `>=`          | Relational             | Left to Right |
| 7        | `==` `!=`                  | Equality               | Left to Right |
| 8        | `&`                        | Bitwise AND            | Left to Right |
| 9        | `^`                        | Bitwise XOR            | Left to Right |
| 10       | `\|`                       | Bitwise OR             | Left to Right |
| 11       | `&&`                       | Logical AND            | Left to Right |
| 12       | `\|\|`                     | Logical OR             | Left to Right |
| 13       | `?:`                       | Ternary                | Right to Left |
| 14       | `=` `+=` `-=` etc.         | Assignment             | Right to Left |
| 15 (Low) | `,`                        | Comma                  | Left to Right |

```c
#include <stdio.h>

int main() {
    int result;
    
    // * has higher precedence than +
    result = 2 + 3 * 4;
    printf("2 + 3 * 4 = %d\n", result);      // 14 (not 20)
    
    // Use parentheses to change order
    result = (2 + 3) * 4;
    printf("(2 + 3) * 4 = %d\n", result);    // 20
    
    // Relational before logical
    int x = 5;
    printf("%d\n", x > 3 && x < 10);          // 1 (true)
    
    return 0;
}
```

> **Tip:** When in doubt, use **parentheses `()`** to make the order clear!

---

## Summary

```c
// Arithmetic:    +  -  *  /  %
// Relational:    ==  !=  >  <  >=  <=
// Logical:       &&  ||  !
// Assignment:    =  +=  -=  *=  /=  %=
// Bitwise:       &  |  ^  ~  <<  >>
// Increment:     ++  --
// Ternary:       condition ? true : false
// Comma:         expr1, expr2
```

---

[← Previous: Chapter 2 — Data Types](02_Data_Types_and_Variables.md) | [Next: Chapter 4 — Control Flow →](04_Control_Flow.md)
