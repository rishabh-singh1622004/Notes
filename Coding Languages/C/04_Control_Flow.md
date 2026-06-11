# Chapter 4: Control Flow (Decision Making & Loops)

---

## 4.1 What is Control Flow?

By default, C executes code **line by line** from top to bottom. **Control flow** statements let you change this order — make decisions, repeat tasks, or skip code.

```mermaid
flowchart TB
    A[Control Flow] --> B[Decision Making]
    A --> C[Loops]
    A --> D[Jump Statements]
    B --> B1[if]
    B --> B2[if-else]
    B --> B3[else if ladder]
    B --> B4[switch]
    C --> C1[for]
    C --> C2[while]
    C --> C3[do-while]
    D --> D1[break]
    D --> D2[continue]
    D --> D3[goto]
```

---

## 4.2 if Statement

Executes code **only if** a condition is true.

```mermaid
flowchart TD
    A[Start] --> B{Condition?}
    B -- True --> C[Execute Code]
    B -- False --> D[Skip]
    C --> D
    D --> E[Continue Program]
```

```c
#include <stdio.h>

int main() {
    int age = 20;
    
    if (age >= 18) {
        printf("You are an adult.\n");
    }
    
    // Single statement — braces optional (but recommended)
    if (age >= 18)
        printf("You can vote.\n");
    
    return 0;
}
```

**Output:**
```
You are an adult.
You can vote.
```

---

## 4.3 if-else Statement

Executes one block if condition is true, another if false.

```mermaid
flowchart TD
    A[Start] --> B{Condition?}
    B -- True --> C[Execute Block 1]
    B -- False --> D[Execute Block 2]
    C --> E[Continue]
    D --> E
```

```c
#include <stdio.h>

int main() {
    int number = -5;
    
    if (number >= 0) {
        printf("%d is positive.\n", number);
    } else {
        printf("%d is negative.\n", number);
    }
    
    return 0;
}
```

**Output:**
```
-5 is negative.
```

---

## 4.4 else if Ladder

Check **multiple conditions** one after another.

```mermaid
flowchart TD
    A[Start] --> B{Condition 1?}
    B -- True --> C[Block 1]
    B -- False --> D{Condition 2?}
    D -- True --> E[Block 2]
    D -- False --> F{Condition 3?}
    F -- True --> G[Block 3]
    F -- False --> H[else Block]
    C --> I[Continue]
    E --> I
    G --> I
    H --> I
```

```c
#include <stdio.h>

int main() {
    int marks = 75;
    
    if (marks >= 90) {
        printf("Grade: A\n");
    } else if (marks >= 80) {
        printf("Grade: B\n");
    } else if (marks >= 70) {
        printf("Grade: C\n");
    } else if (marks >= 60) {
        printf("Grade: D\n");
    } else {
        printf("Grade: F (Fail)\n");
    }
    
    return 0;
}
```

**Output:**
```
Grade: C
```

---

## 4.5 Nested if

An `if` statement inside another `if`.

```c
#include <stdio.h>

int main() {
    int age = 25;
    int hasLicense = 1;
    
    if (age >= 18) {
        if (hasLicense) {
            printf("You can drive.\n");
        } else {
            printf("Get a license first.\n");
        }
    } else {
        printf("You are too young to drive.\n");
    }
    
    return 0;
}
```

**Output:**
```
You can drive.
```

---

## 4.6 switch Statement

Used when you want to compare **one variable** against **many values**. Cleaner than long `else if` chains.

```mermaid
flowchart TD
    A[switch expression] --> B{case 1?}
    B -- Match --> C[Execute case 1]
    B -- No Match --> D{case 2?}
    D -- Match --> E[Execute case 2]
    D -- No Match --> F{case 3?}
    F -- Match --> G[Execute case 3]
    F -- No Match --> H[default]
    C --> I[break]
    E --> I
    G --> I
    H --> I
    I --> J[Continue Program]
```

```c
#include <stdio.h>

int main() {
    int day = 3;
    
    switch (day) {
        case 1:
            printf("Monday\n");
            break;
        case 2:
            printf("Tuesday\n");
            break;
        case 3:
            printf("Wednesday\n");
            break;
        case 4:
            printf("Thursday\n");
            break;
        case 5:
            printf("Friday\n");
            break;
        case 6:
            printf("Saturday\n");
            break;
        case 7:
            printf("Sunday\n");
            break;
        default:
            printf("Invalid day!\n");
    }
    
    return 0;
}
```

**Output:**
```
Wednesday
```

### Important Rules for switch

| Rule                                          | Details                              |
|-----------------------------------------------|--------------------------------------|
| Expression must be `int` or `char`            | No `float`, `double`, or `string`    |
| `case` values must be constants               | No variables allowed in `case`       |
| `break` is needed after each case             | Without it, execution "falls through"|
| `default` is optional                         | Runs if no case matches              |

### Fall-Through Example (Without break)

```c
#include <stdio.h>

int main() {
    int num = 2;
    
    switch (num) {
        case 1: printf("One\n");
        case 2: printf("Two\n");    // Matches here
        case 3: printf("Three\n");  // Falls through!
        case 4: printf("Four\n");   // Falls through!
        default: printf("Default\n");
    }
    
    return 0;
}
```

**Output (notice fall-through):**
```
Two
Three
Four
Default
```

### Grouping Cases

```c
#include <stdio.h>

int main() {
    char ch = 'A';
    
    switch (ch) {
        case 'a':
        case 'e':
        case 'i':
        case 'o':
        case 'u':
        case 'A':
        case 'E':
        case 'I':
        case 'O':
        case 'U':
            printf("%c is a vowel.\n", ch);
            break;
        default:
            printf("%c is a consonant.\n", ch);
    }
    
    return 0;
}
```

---

## 4.7 for Loop

Repeats code a **known number of times**.

```mermaid
flowchart TD
    A[Initialize] --> B{Condition?}
    B -- True --> C[Execute Body]
    C --> D[Update]
    D --> B
    B -- False --> E[Exit Loop]
```

### Syntax
```
for (initialization; condition; update) {
    // code to repeat
}
```

```c
#include <stdio.h>

int main() {
    // Print numbers 1 to 5
    for (int i = 1; i <= 5; i++) {
        printf("%d ", i);
    }
    printf("\n");
    
    // Print even numbers 2 to 10
    for (int i = 2; i <= 10; i += 2) {
        printf("%d ", i);
    }
    printf("\n");
    
    // Countdown
    for (int i = 5; i >= 1; i--) {
        printf("%d ", i);
    }
    printf("\n");
    
    return 0;
}
```

**Output:**
```
1 2 3 4 5
2 4 6 8 10
5 4 3 2 1
```

### How for Loop Executes

```
for (int i = 1; i <= 3; i++)
     ─────┬──  ───┬──  ─┬─
           │       │     │
    Step 1: Run once   │     │
           │       │     │
    Step 2: Check ──┘     │
           │             │
    Step 3: Execute body  │
           │             │
    Step 4: Update ──────┘
           │
    Step 5: Go to Step 2
```

| Iteration | i value | Condition (i <= 3) | Action    |
|-----------|---------|--------------------|-----------|
| 1st       | 1       | true               | Print 1   |
| 2nd       | 2       | true               | Print 2   |
| 3rd       | 3       | true               | Print 3   |
| 4th       | 4       | false              | Exit loop |

---

## 4.8 while Loop

Repeats code **while a condition is true**. Use when the number of iterations is unknown.

```mermaid
flowchart TD
    A[Start] --> B{Condition?}
    B -- True --> C[Execute Body]
    C --> B
    B -- False --> D[Exit Loop]
```

```c
#include <stdio.h>

int main() {
    // Print 1 to 5
    int i = 1;
    while (i <= 5) {
        printf("%d ", i);
        i++;
    }
    printf("\n");
    
    // Sum digits of a number
    int num = 1234;
    int sum = 0;
    while (num > 0) {
        sum += num % 10;   // Get last digit
        num /= 10;         // Remove last digit
    }
    printf("Sum of digits: %d\n", sum);   // 10
    
    return 0;
}
```

**Output:**
```
1 2 3 4 5
Sum of digits: 10
```

---

## 4.9 do-while Loop

Executes the body **at least once**, then checks the condition. Useful for menus and input validation.

```mermaid
flowchart TD
    A[Start] --> B[Execute Body]
    B --> C{Condition?}
    C -- True --> B
    C -- False --> D[Exit Loop]
```

```c
#include <stdio.h>

int main() {
    int num;
    
    // Keep asking until user enters a positive number
    do {
        printf("Enter a positive number: ");
        scanf("%d", &num);
    } while (num <= 0);
    
    printf("You entered: %d\n", num);
    
    return 0;
}
```

### while vs do-while

```c
#include <stdio.h>

int main() {
    int x = 10;
    
    // while: condition checked FIRST — body never runs
    while (x < 5) {
        printf("while: %d\n", x);   // Never printed
    }
    
    // do-while: body runs FIRST — executes at least once
    do {
        printf("do-while: %d\n", x); // Prints once!
    } while (x < 5);
    
    return 0;
}
```

**Output:**
```
do-while: 10
```

---

## 4.10 Loop Comparison

| Feature          | `for`                      | `while`            | `do-while`            |
|-----------------|----------------------------|--------------------|-----------------------|
| Best for         | Known iterations           | Unknown iterations | At least 1 execution  |
| Condition check  | Before body                | Before body        | After body            |
| Syntax           | Compact (init+cond+update) | Separate parts     | Separate + semicolon  |
| Min executions   | 0                          | 0                  | 1                     |

---

## 4.11 Nested Loops

A loop inside another loop. The **inner loop** runs completely for each iteration of the **outer loop**.

```c
#include <stdio.h>

int main() {
    // Multiplication Table (1-5)
    for (int i = 1; i <= 5; i++) {
        for (int j = 1; j <= 5; j++) {
            printf("%4d", i * j);
        }
        printf("\n");
    }
    
    return 0;
}
```

**Output:**
```
   1   2   3   4   5
   2   4   6   8  10
   3   6   9  12  15
   4   8  12  16  20
   5  10  15  20  25
```

### Pattern Printing — Right Triangle

```c
#include <stdio.h>

int main() {
    int rows = 5;
    
    for (int i = 1; i <= rows; i++) {
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");
    }
    
    return 0;
}
```

**Output:**
```
* 
* * 
* * * 
* * * * 
* * * * * 
```

---

## 4.12 break Statement

**Exits** the loop immediately.

```mermaid
flowchart TD
    A[Loop Start] --> B{Condition?}
    B -- True --> C{break?}
    C -- Yes --> D[Exit Loop]
    C -- No --> E[Execute Body]
    E --> B
    B -- False --> D
```

```c
#include <stdio.h>

int main() {
    // Stop when we find 5
    for (int i = 1; i <= 10; i++) {
        if (i == 5) {
            printf("Found 5! Stopping.\n");
            break;
        }
        printf("%d ", i);
    }
    printf("\n");
    
    return 0;
}
```

**Output:**
```
1 2 3 4 Found 5! Stopping.
```

---

## 4.13 continue Statement

**Skips** the current iteration and moves to the next one.

```mermaid
flowchart TD
    A[Loop Start] --> B{Condition?}
    B -- True --> C{continue?}
    C -- Yes --> D[Skip to Update]
    C -- No --> E[Execute Body]
    E --> D
    D --> B
    B -- False --> F[Exit Loop]
```

```c
#include <stdio.h>

int main() {
    // Skip even numbers
    for (int i = 1; i <= 10; i++) {
        if (i % 2 == 0) {
            continue;   // Skip this iteration
        }
        printf("%d ", i);
    }
    printf("\n");
    
    return 0;
}
```

**Output:**
```
1 3 5 7 9
```

---

## 4.14 break vs continue

| Feature    | `break`                       | `continue`                    |
|-----------|-------------------------------|-------------------------------|
| Action     | Exits the entire loop         | Skips current iteration only  |
| After it   | Code after loop runs          | Next iteration begins         |
| Use case   | Stop searching when found     | Skip unwanted values          |

---

## 4.15 goto Statement

Jumps to a **labeled** statement. **Avoid using goto** — it makes code hard to read.

```c
#include <stdio.h>

int main() {
    int num;
    
    printf("Enter a positive number: ");
    scanf("%d", &num);
    
    if (num <= 0) {
        goto error;   // Jump to 'error' label
    }
    
    printf("You entered: %d\n", num);
    goto end;         // Jump to 'end' label
    
error:
    printf("Error: Number must be positive!\n");
    
end:
    printf("Program finished.\n");
    
    return 0;
}
```

> **Warning:** `goto` is generally considered bad practice. Use loops and functions instead.

---

## 4.16 Infinite Loops

Loops that run forever (until manually stopped or `break` is used).

```c
#include <stdio.h>

int main() {
    // Method 1: for(;;)
    // for (;;) {
    //     printf("Infinite!\n");
    // }
    
    // Method 2: while(1)
    // while (1) {
    //     printf("Infinite!\n");
    // }
    
    // Practical: Menu-driven program
    int choice;
    while (1) {
        printf("\n--- Menu ---\n");
        printf("1. Say Hello\n");
        printf("2. Say Bye\n");
        printf("3. Exit\n");
        printf("Choice: ");
        scanf("%d", &choice);
        
        switch (choice) {
            case 1: printf("Hello!\n"); break;
            case 2: printf("Bye!\n"); break;
            case 3: printf("Exiting...\n"); goto done;
            default: printf("Invalid choice!\n");
        }
    }
    
done:
    return 0;
}
```

---

## 4.17 Practical Examples

### Example 1: Factorial

```c
#include <stdio.h>

int main() {
    int n = 5;
    int factorial = 1;
    
    for (int i = 1; i <= n; i++) {
        factorial *= i;
    }
    
    printf("%d! = %d\n", n, factorial);   // 5! = 120
    return 0;
}
```

### Example 2: Fibonacci Series

```c
#include <stdio.h>

int main() {
    int n = 10, a = 0, b = 1;
    
    printf("Fibonacci: ");
    for (int i = 0; i < n; i++) {
        printf("%d ", a);
        int temp = a + b;
        a = b;
        b = temp;
    }
    printf("\n");
    
    return 0;
}
```

**Output:**
```
Fibonacci: 0 1 1 2 3 5 8 13 21 34
```

### Example 3: Check Prime Number

```c
#include <stdio.h>

int main() {
    int num = 29;
    int isPrime = 1;
    
    if (num <= 1) {
        isPrime = 0;
    }
    
    for (int i = 2; i * i <= num; i++) {
        if (num % i == 0) {
            isPrime = 0;
            break;
        }
    }
    
    if (isPrime)
        printf("%d is a Prime number.\n", num);
    else
        printf("%d is not a Prime number.\n", num);
    
    return 0;
}
```

---

## Summary

```c
// Decision Making
if (condition) { }
if (cond) { } else { }
if (c1) { } else if (c2) { } else { }
switch (var) { case val: ...; break; default: ...; }

// Loops
for (init; condition; update) { }
while (condition) { }
do { } while (condition);

// Jump
break;       // Exit loop
continue;    // Skip iteration
goto label;  // Jump (avoid!)
```

---

[← Previous: Chapter 3 — Operators](03_Operators.md) | [Next: Chapter 5 — Functions →](05_Functions.md)
