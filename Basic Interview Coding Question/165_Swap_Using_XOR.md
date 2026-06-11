# 165 - Swap Two Numbers Using XOR

## Problem

Swap two numbers **without using a temporary variable**, using **XOR** bitwise operator.

**Example:**
- Input: `a = 5, b = 9`
- Output: `a = 9, b = 5`

---

## Logic

Three XOR operations swap the values:

```
Step 1: a = a ^ b
Step 2: b = a ^ b   → b becomes original a
Step 3: a = a ^ b   → a becomes original b
```

**Walkthrough:** `a = 5 (0101)`, `b = 9 (1001)`

```
Step 1: a = 5 ^ 9 = 0101 ^ 1001 = 1100 (12)
Step 2: b = 12 ^ 9 = 1100 ^ 1001 = 0101 (5)  ← original a
Step 3: a = 12 ^ 5 = 1100 ^ 0101 = 1001 (9)  ← original b
```

**Why it works:** XOR stores the "difference" between two numbers. Applying it again recovers the original values.

> ⚠️ **Note:** This fails if `a` and `b` refer to the **same memory location** (both become 0).

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int a, b;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    printf("Before swap: a = %d, b = %d\n", a, b);

    a = a ^ b;
    b = a ^ b;
    a = a ^ b;

    printf("After swap:  a = %d, b = %d\n", a, b);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int a, b;
    cout << "Enter two numbers: ";
    cin >> a >> b;

    cout << "Before swap: a = " << a << ", b = " << b << endl;

    a = a ^ b;
    b = a ^ b;
    a = a ^ b;

    cout << "After swap:  a = " << a << ", b = " << b << endl;

    return 0;
}
```

### Python

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

print(f"Before swap: a = {a}, b = {b}")

a = a ^ b
b = a ^ b
a = a ^ b

print(f"After swap:  a = {a}, b = {b}")
```

---

## Sample Output

```
Enter two numbers: 5 9
Before swap: a = 5, b = 9
After swap:  a = 9, b = 5
```

---

## Comparison of Swap Methods

| Method | Temp Variable | Overflow Risk | Same Variable Issue |
|--------|:---:|:---:|:---:|
| Using temp | Yes | No | No |
| Using XOR  | No  | No | Yes (if same address) |
| Using +/-  | No  | Yes | No |

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time   | O(1)  |
| Space  | O(1)  |

---

[⬅ Back to Index](0-index.md)
