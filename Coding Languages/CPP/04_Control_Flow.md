# Chapter 04 — Control Flow

## What is Control Flow?

Control flow determines the **order in which statements are executed**. By default, code runs from top to bottom (sequentially). Control flow statements let you **make decisions**, **repeat actions**, and **skip code**.

```mermaid
flowchart TD
    A["Control Flow"] --> B["Conditional\n(Decision Making)"]
    A --> C["Loops\n(Repetition)"]
    A --> D["Jump Statements\n(break, continue, goto)"]
    B --> B1["if"]
    B --> B2["if-else"]
    B --> B3["else if ladder"]
    B --> B4["switch"]
    C --> C1["for"]
    C --> C2["while"]
    C --> C3["do-while"]
    C --> C4["range-based for"]
```

---

## 1. `if` Statement

Executes a block of code **only if** the condition is `true`.

```cpp
#include <iostream>
using namespace std;

int main() {
    int age = 20;

    if (age >= 18) {
        cout << "You are an adult." << endl;
    }

    return 0;
}
```

**Output:** `You are an adult.`

```mermaid
flowchart TD
    A["Start"] --> B{"age >= 18?"}
    B -->|Yes| C["Print: You are an adult"]
    B -->|No| D["Skip"]
    C --> E["End"]
    D --> E
```

---

## 2. `if-else` Statement

Executes one block if the condition is `true`, another if it's `false`.

```cpp
#include <iostream>
using namespace std;

int main() {
    int number = -5;

    if (number >= 0) {
        cout << "Positive number" << endl;
    } else {
        cout << "Negative number" << endl;
    }

    return 0;
}
```

**Output:** `Negative number`

---

## 3. `else if` Ladder

Check **multiple conditions** one by one.

```cpp
#include <iostream>
using namespace std;

int main() {
    int marks = 75;

    if (marks >= 90) {
        cout << "Grade: A" << endl;
    } else if (marks >= 80) {
        cout << "Grade: B" << endl;
    } else if (marks >= 70) {
        cout << "Grade: C" << endl;
    } else if (marks >= 60) {
        cout << "Grade: D" << endl;
    } else {
        cout << "Grade: F (Fail)" << endl;
    }

    return 0;
}
```

**Output:** `Grade: C`

```mermaid
flowchart TD
    A["Start"] --> B{"marks >= 90?"}
    B -->|Yes| G1["Grade A"]
    B -->|No| C{"marks >= 80?"}
    C -->|Yes| G2["Grade B"]
    C -->|No| D{"marks >= 70?"}
    D -->|Yes| G3["Grade C"]
    D -->|No| E{"marks >= 60?"}
    E -->|Yes| G4["Grade D"]
    E -->|No| G5["Grade F"]
```

---

## 4. Nested `if`

An `if` inside another `if`.

```cpp
#include <iostream>
using namespace std;

int main() {
    int age = 25;
    bool hasID = true;

    if (age >= 18) {
        if (hasID) {
            cout << "Entry allowed." << endl;
        } else {
            cout << "Please bring your ID." << endl;
        }
    } else {
        cout << "You are too young." << endl;
    }

    return 0;
}
```

---

## 5. `switch` Statement

Used when you need to compare a variable against **many specific values**. Cleaner than long `else if` chains.

```cpp
#include <iostream>
using namespace std;

int main() {
    int day = 3;

    switch (day) {
        case 1:
            cout << "Monday" << endl;
            break;
        case 2:
            cout << "Tuesday" << endl;
            break;
        case 3:
            cout << "Wednesday" << endl;
            break;
        case 4:
            cout << "Thursday" << endl;
            break;
        case 5:
            cout << "Friday" << endl;
            break;
        case 6:
            cout << "Saturday" << endl;
            break;
        case 7:
            cout << "Sunday" << endl;
            break;
        default:
            cout << "Invalid day!" << endl;
    }

    return 0;
}
```

**Output:** `Wednesday`

### Important Rules for `switch`:
- The expression must be an **integer** or **char** (not `float`, `double`, or `string`)
- Each `case` must end with `break;` — otherwise it **falls through** to the next case
- `default` is optional — runs when no case matches

### Fall-Through Example (Without `break`)

```cpp
switch (day) {
    case 6:
    case 7:
        cout << "Weekend!" << endl;
        break;
    default:
        cout << "Weekday" << endl;
}
```

Here, both case 6 and case 7 run the same code — this is intentional fall-through.

---

## 6. `for` Loop

Repeats code a **known number of times**.

**Syntax:**
```cpp
for (initialization; condition; update) {
    // code to repeat
}
```

```cpp
#include <iostream>
using namespace std;

int main() {
    // Print numbers 1 to 5
    for (int i = 1; i <= 5; i++) {
        cout << i << " ";
    }
    cout << endl;

    return 0;
}
```

**Output:** `1 2 3 4 5`

### How the `for` Loop Works

```mermaid
flowchart TD
    A["Initialize\ni = 1"] --> B{"Condition\ni <= 5?"}
    B -->|Yes| C["Execute Body\nprint i"]
    C --> D["Update\ni++"]
    D --> B
    B -->|No| E["Exit Loop"]
```

### Counting Backwards

```cpp
for (int i = 5; i >= 1; i--) {
    cout << i << " ";
}
// Output: 5 4 3 2 1
```

---

## 7. `while` Loop

Repeats code **as long as a condition is true**. Use when you **don't know** how many times to loop.

```cpp
#include <iostream>
using namespace std;

int main() {
    int count = 1;

    while (count <= 5) {
        cout << count << " ";
        count++;
    }
    cout << endl;

    return 0;
}
```

**Output:** `1 2 3 4 5`

### Practical Example: Keep Asking Until Valid Input

```cpp
#include <iostream>
using namespace std;

int main() {
    int password;

    cout << "Enter password (1234): ";
    cin >> password;

    while (password != 1234) {
        cout << "Wrong! Try again: ";
        cin >> password;
    }

    cout << "Access granted!" << endl;
    return 0;
}
```

---

## 8. `do-while` Loop

Same as `while`, but the body runs **at least once** (checks condition **after** executing).

```cpp
#include <iostream>
using namespace std;

int main() {
    int number;

    do {
        cout << "Enter a positive number: ";
        cin >> number;
    } while (number <= 0);   // keeps asking until positive

    cout << "You entered: " << number << endl;
    return 0;
}
```

### `while` vs `do-while`

```mermaid
flowchart LR
    subgraph "while loop"
        A1{"Condition?"} -->|Yes| B1["Body"]
        B1 --> A1
        A1 -->|No| C1["Exit"]
    end
    subgraph "do-while loop"
        B2["Body"] --> A2{"Condition?"}
        A2 -->|Yes| B2
        A2 -->|No| C2["Exit"]
    end
```

| | `while` | `do-while` |
|---|---------|-----------|
| Checks condition | **Before** body | **After** body |
| Minimum runs | **0** times | **1** time |

---

## 9. Range-Based `for` Loop (C++11)

A simpler way to loop through arrays, vectors, or any collection.

```cpp
#include <iostream>
using namespace std;

int main() {
    int numbers[] = {10, 20, 30, 40, 50};

    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;

    return 0;
}
```

**Output:** `10 20 30 40 50`

---

## 10. Nested Loops

A loop inside another loop. The **inner loop runs completely** for each iteration of the outer loop.

```cpp
#include <iostream>
using namespace std;

int main() {
    // Print a multiplication table (1-5)
    for (int i = 1; i <= 5; i++) {
        for (int j = 1; j <= 5; j++) {
            cout << i * j << "\t";
        }
        cout << endl;
    }

    return 0;
}
```

**Output:**
```
1	2	3	4	5
2	4	6	8	10
3	6	9	12	15
4	8	12	16	20
5	10	15	20	25
```

### Pattern Example: Right Triangle

```cpp
#include <iostream>
using namespace std;

int main() {
    int rows = 5;

    for (int i = 1; i <= rows; i++) {
        for (int j = 1; j <= i; j++) {
            cout << "* ";
        }
        cout << endl;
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

## 11. Jump Statements

### `break` — Exit the Loop Immediately

```cpp
#include <iostream>
using namespace std;

int main() {
    for (int i = 1; i <= 10; i++) {
        if (i == 5) {
            break;   // stop the loop when i is 5
        }
        cout << i << " ";
    }
    cout << endl;

    return 0;
}
```

**Output:** `1 2 3 4`

### `continue` — Skip the Current Iteration

```cpp
#include <iostream>
using namespace std;

int main() {
    for (int i = 1; i <= 10; i++) {
        if (i % 2 == 0) {
            continue;   // skip even numbers
        }
        cout << i << " ";
    }
    cout << endl;

    return 0;
}
```

**Output:** `1 3 5 7 9`

### `goto` — Jump to a Label (Avoid Using!)

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Step 1" << endl;
    goto step3;   // jumps directly to step3

    cout << "Step 2" << endl;   // this is SKIPPED

step3:
    cout << "Step 3" << endl;

    return 0;
}
```

**Output:**
```
Step 1
Step 3
```

> **Warning:** `goto` makes code hard to read and debug. **Avoid using it** in real programs.

---

## 12. Infinite Loops

A loop that never ends. Usually a bug, but sometimes intentional (like game loops or servers).

```cpp
// Intentional infinite loop
while (true) {
    cout << "Running forever..." << endl;
    // use break to exit when needed
}

// Another way
for (;;) {
    // infinite
}
```

---

## Practice Exercises

1. Write a program to check if a number is **positive, negative, or zero**.
2. Create a **simple calculator** using `switch` (add, subtract, multiply, divide).
3. Print the **Fibonacci series** up to `n` terms using a loop.
4. Write a program to check if a number is **prime**.
5. Print this pattern using nested loops:
   ```
       *
      ***
     *****
    *******
   *********
   ```
6. Write a program to find the **factorial** of a number.
7. Use a `do-while` loop to create a **menu-driven program** (e.g., a calculator with an option to repeat).

---

[⬅️ Previous: Operators](03_Operators.md) | [Next: Functions ➡️](05_Functions.md)
