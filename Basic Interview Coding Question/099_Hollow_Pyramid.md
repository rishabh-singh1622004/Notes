# 099 – Hollow Pyramid Pattern

## Problem

Print a hollow pyramid pattern using stars (`*`) for `n` rows.

**Example (n = 5):**
```
        *
      *   *
    *       *
  *           *
* * * * * * * * *
```

---

## Logic

1. For each row `i` from `1` to `n`:
   - Print `n - i` leading spaces.
   - **First row:** Print a single star.
   - **Last row:** Print all `2*n - 1` stars.
   - **Middle rows:** Print star, then spaces, then star (only the borders).

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n = 5;

    for (int i = 1; i <= n; i++) {
        // Leading spaces
        for (int j = 1; j <= n - i; j++)
            printf("  ");

        if (i == 1) {
            printf("*");
        } else if (i == n) {
            for (int j = 1; j <= 2 * n - 1; j++)
                printf("* ");
        } else {
            printf("*");
            for (int j = 1; j <= 2 * (i - 1) - 1; j++)
                printf("  ");
            printf("  *");
        }
        printf("\n");
    }

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int n = 5;

    for (int i = 1; i <= n; i++) {
        // Leading spaces
        for (int j = 1; j <= n - i; j++)
            cout << "  ";

        if (i == 1) {
            cout << "*";
        } else if (i == n) {
            for (int j = 1; j <= 2 * n - 1; j++)
                cout << "* ";
        } else {
            cout << "*";
            for (int j = 1; j <= 2 * (i - 1) - 1; j++)
                cout << "  ";
            cout << "  *";
        }
        cout << endl;
    }

    return 0;
}
```

### Python

```python
n = 5

for i in range(1, n + 1):
    spaces = "  " * (n - i)
    if i == 1:
        print(spaces + "*")
    elif i == n:
        print("* " * (2 * n - 1))
    else:
        inner = "  " * (2 * (i - 1) - 1)
        print(spaces + "*" + inner + "  *")
```

---

## Sample Output

```
        *
      *     *
    *         *
  *             *
* * * * * * * * * 
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n²) |
| Space | O(1) |

---

[⬅ Back to Index](0-index.md)
