# 096 – Inverted Pyramid Pattern

## Problem

Print an inverted centered pyramid pattern using stars (`*`) for `n` rows.

**Example (n = 5):**
```
* * * * * * * * *
  * * * * * * *
    * * * * *
      * * *
        *
```

---

## Logic

1. Outer loop runs from `n` down to `1`.
2. First inner loop prints `n - i` spaces (for centering).
3. Second inner loop prints `2*i - 1` stars.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n = 5;

    for (int i = n; i >= 1; i--) {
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

    for (int i = n; i >= 1; i--) {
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

for i in range(n, 0, -1):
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
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n²) |
| Space | O(1) |

---

[⬅ Back to Index](0-index.md)
