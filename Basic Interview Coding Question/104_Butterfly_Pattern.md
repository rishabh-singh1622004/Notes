# 104 – Butterfly Pattern

## Problem

Print a butterfly pattern using stars (`*`) for `n` rows (per half).

**Example (n = 5):**
```
*                 *
* *             * *
* * *         * * *
* * * *     * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * *     * * * *
* * *         * * *
* *             * *
*                 *
```

---

## Logic

1. **Upper half:** For row `i` from `1` to `n`:
   - Print `i` stars, then `2*(n-i)` spaces, then `i` stars.
2. **Lower half:** For row `i` from `n` down to `1`:
   - Same pattern as upper half.

---

## Code

### C

```c
#include <stdio.h>

void printHalf(int n, int start, int end, int step) {
    for (int i = start; i != end + step; i += step) {
        for (int j = 1; j <= i; j++)
            printf("* ");
        for (int j = 1; j <= 2 * (n - i); j++)
            printf("  ");
        for (int j = 1; j <= i; j++)
            printf("* ");
        printf("\n");
    }
}

int main() {
    int n = 5;
    printHalf(n, 1, n, 1);   // Upper half
    printHalf(n, n, 1, -1);  // Lower half
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

void printHalf(int n, int start, int end, int step) {
    for (int i = start; i != end + step; i += step) {
        for (int j = 1; j <= i; j++)
            cout << "* ";
        for (int j = 1; j <= 2 * (n - i); j++)
            cout << "  ";
        for (int j = 1; j <= i; j++)
            cout << "* ";
        cout << endl;
    }
}

int main() {
    int n = 5;
    printHalf(n, 1, n, 1);   // Upper half
    printHalf(n, n, 1, -1);  // Lower half
    return 0;
}
```

### Python

```python
n = 5

def print_half(start, end, step):
    i = start
    while (step > 0 and i <= end) or (step < 0 and i >= end):
        left = "* " * i
        middle = "  " * (2 * (n - i))
        right = "* " * i
        print(left + middle + right)
        i += step

print_half(1, n, 1)   # Upper half
print_half(n, 1, -1)  # Lower half
```

---

## Sample Output

```
*                 * 
* *             * * 
* * *         * * * 
* * * *     * * * * 
* * * * * * * * * * 
* * * * * * * * * * 
* * * *     * * * * 
* * *         * * * 
* *             * * 
*                 * 
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n²) |
| Space | O(1) |

---

[⬅ Back to Index](0-index.md)
