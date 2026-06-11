# 097 – Diamond Star Pattern

## Problem

Print a diamond pattern using stars (`*`) for `n` rows (upper half).

**Example (n = 5):**
```
        *
      * * *
    * * * * *
  * * * * * * *
* * * * * * * * *
  * * * * * * *
    * * * * *
      * * *
        *
```

---

## Logic

1. **Upper half (pyramid):** For rows `1` to `n`, print `n-i` spaces followed by `2*i-1` stars.
2. **Lower half (inverted pyramid):** For rows `n-1` down to `1`, print `n-i` spaces followed by `2*i-1` stars.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n = 5;

    // Upper half
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n - i; j++)
            printf("  ");
        for (int j = 1; j <= 2 * i - 1; j++)
            printf("* ");
        printf("\n");
    }

    // Lower half
    for (int i = n - 1; i >= 1; i--) {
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

    // Upper half
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n - i; j++)
            cout << "  ";
        for (int j = 1; j <= 2 * i - 1; j++)
            cout << "* ";
        cout << endl;
    }

    // Lower half
    for (int i = n - 1; i >= 1; i--) {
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

# Upper half
for i in range(1, n + 1):
    print("  " * (n - i) + "* " * (2 * i - 1))

# Lower half
for i in range(n - 1, 0, -1):
    print("  " * (n - i) + "* " * (2 * i - 1))
```

---

## Sample Output

```
        * 
      * * * 
    * * * * * 
  * * * * * * * 
* * * * * * * * * 
  * * * * * * * 
    * * * * * 
      * * * 
        * 
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n²) |
| Space | O(1) |

---

[⬅ Back to Index](0-index.md)
