# 025 - Swap Two Numbers (With and Without Temp)

## Problem

Swap the values of two variables.

**Example:**
- Input: `a = 5, b = 10`
- Output: `a = 10, b = 5`

---

## Logic

### Method 1: Using a Temporary Variable
1. Store `a` in `temp`.
2. Set `a = b`.
3. Set `b = temp`.

### Method 2: Without Temp (Using Arithmetic)
1. `a = a + b`
2. `b = a - b` (now b has original a)
3. `a = a - b` (now a has original b)

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int a, b, temp;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    printf("Before swap: a = %d, b = %d\n", a, b);

    // Method 1: Using temp
    temp = a;
    a = b;
    b = temp;
    printf("After swap (with temp): a = %d, b = %d\n", a, b);

    // Swap back using Method 2: Without temp
    a = a + b;
    b = a - b;
    a = a - b;
    printf("After swap (without temp): a = %d, b = %d\n", a, b);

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

    // Method 1: Using swap()
    swap(a, b);
    cout << "After swap: a = " << a << ", b = " << b << endl;

    // Method 2: Without temp (using XOR)
    a = a ^ b;
    b = a ^ b;
    a = a ^ b;
    cout << "After swap (XOR): a = " << a << ", b = " << b << endl;

    return 0;
}
```

### Python

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

print(f"Before swap: a = {a}, b = {b}")

# Python swap (simplest)
a, b = b, a

print(f"After swap: a = {a}, b = {b}")
```

---

## Sample Output

```
Enter two numbers: 5 10
Before swap: a = 5, b = 10
After swap: a = 10, b = 5
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) | O(1) |

---

[⬅ Back to Index](README.md)
