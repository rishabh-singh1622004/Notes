# 105 – Sandglass / Hourglass Pattern

## Problem

Print a sandglass (hourglass) pattern using stars (`*`) for `n` rows (per half).

**Example (n = 5):**
```
* * * * * * * * *
  * * * * * * *
    * * * * *
      * * *
        *
      * * *
    * * * * *
  * * * * * * *
* * * * * * * * *
```

---

## Logic

1. **Upper half (inverted pyramid):** For row `i` from `n` down to `1`:
   - Print `n - i` spaces, then `2*i - 1` stars.
2. **Lower half (pyramid):** For row `i` from `2` to `n`:
   - Print `n - i` spaces, then `2*i - 1` stars.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n = 5;

    // Upper half (inverted pyramid)
    for (int i = n; i >= 1; i--) {
        for (int j = 1; j <= n - i; j++)
            printf("  ");
        for (int j = 1; j <= 2 * i - 1; j++)
            printf("* ");
        printf("\n");
    }

    // Lower half (pyramid, starting from row 2)
    for (int i = 2; i <= n; i++) {
        for (int j = 1; j <= n - i; j++)
            printf("  ");
        for (int j = 1; j <= 2 * i - 1; j++)
            printf("* ");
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

    // Upper half (inverted pyramid)
    for (int i = n; i >= 1; i--) {
        for (int j = 1; j <= n - i; j++)
            cout << "  ";
        for (int j = 1; j <= 2 * i - 1; j++)
            cout << "* ";
        cout << endl;
    }

    // Lower half (pyramid, starting from row 2)
    for (int i = 2; i <= n; i++) {
        for (int j = 1; j <= n - i; j++)
            cout << "  ";
        for (int j = 1; j <= 2 * i - 1; j++)
            cout << "* ";
        cout << endl;
    }

    return 0;
}
```

### Python

```python
n = 5

# Upper half (inverted pyramid)
for i in range(n, 0, -1):
    print("  " * (n - i) + "* " * (2 * i - 1))

# Lower half (pyramid, starting from row 2)
for i in range(2, n + 1):
    print("  " * (n - i) + "* " * (2 * i - 1))
```

---

## Sample Output

```
* * * * * * * * * 
  * * * * * * * 
    * * * * * 
      * * * 
        * 
      * * * 
    * * * * * 
  * * * * * * * 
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
