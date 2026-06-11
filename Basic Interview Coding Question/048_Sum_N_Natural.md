# 048 - Sum of First N Natural Numbers

## Problem

Find the sum of first N natural numbers (1 + 2 + 3 + ... + N).

**Example:**
- Input: `10`
- Output: `55`

---

## Logic

### Method 1: Using Loop
Add numbers from 1 to N.

### Method 2: Using Formula
`Sum = N × (N + 1) / 2`

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n;

    printf("Enter N: ");
    scanf("%d", &n);

    // Using formula
    int sum = n * (n + 1) / 2;

    printf("Sum of first %d natural numbers = %d\n", n, sum);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;

    cout << "Enter N: ";
    cin >> n;

    // Using formula
    int sum = n * (n + 1) / 2;

    cout << "Sum of first " << n << " natural numbers = " << sum << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter N: "))

# Using formula
total = n * (n + 1) // 2

print(f"Sum of first {n} natural numbers = {total}")
```

---

## Sample Output

```
Enter N: 10
Sum of first 10 natural numbers = 55
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| Loop | O(n) | O(1) |
| Formula | O(1) | O(1) |

---

[⬅ Back to Index](README.md)
