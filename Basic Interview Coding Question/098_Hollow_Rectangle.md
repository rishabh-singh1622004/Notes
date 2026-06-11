# 098 – Hollow Rectangle Pattern

## Problem

Print a hollow rectangle pattern using stars (`*`) of `rows × cols` size.

**Example (rows = 5, cols = 7):**
```
* * * * * * *
*           *
*           *
*           *
* * * * * * *
```

---

## Logic

1. Print star if the position is on the **border** — first row, last row, first column, or last column.
2. Otherwise print a space.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int rows = 5, cols = 7;

    for (int i = 1; i <= rows; i++) {
        for (int j = 1; j <= cols; j++) {
            if (i == 1 || i == rows || j == 1 || j == cols)
                printf("* ");
            else
                printf("  ");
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
    int rows = 5, cols = 7;

    for (int i = 1; i <= rows; i++) {
        for (int j = 1; j <= cols; j++) {
            if (i == 1 || i == rows || j == 1 || j == cols)
                cout << "* ";
            else
                cout << "  ";
        }
        cout << endl;
    }

    return 0;
}
```

### Python

```python
rows, cols = 5, 7

for i in range(1, rows + 1):
    for j in range(1, cols + 1):
        if i == 1 or i == rows or j == 1 or j == cols:
            print("*", end=" ")
        else:
            print(" ", end=" ")
    print()
```

---

## Sample Output

```
* * * * * * * 
*           * 
*           * 
*           * 
* * * * * * * 
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(rows × cols) |
| Space | O(1) |

---

[⬅ Back to Index](0-index.md)
