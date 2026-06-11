# 106 – Zigzag / Wave Pattern

## Problem

Print a zigzag (wave) pattern using stars (`*`) for `n` columns across 3 rows.

**Example (n = 9):**
```
  *       *       *
*   *   *   *   *
      *       *
```

---

## Logic

1. The pattern has exactly **3 rows**.
2. A zigzag cycle repeats every `4` columns.
3. For each position `(row, col)`:
   - **Row 0:** Print `*` when `col % 4 == 2`
   - **Row 1:** Print `*` when `col % 4 == 1` or `col % 4 == 3`
   - **Row 2:** Print `*` when `col % 4 == 0`

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n = 9;

    for (int i = 0; i < 3; i++) {
        for (int j = 1; j <= n; j++) {
            int mod = j % 4;
            if (i == 0 && mod == 2)
                printf("*   ");
            else if (i == 1 && (mod == 1 || mod == 3))
                printf("*   ");
            else if (i == 2 && mod == 0)
                printf("*   ");
            else
                printf("    ");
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
    int n = 9;

    for (int i = 0; i < 3; i++) {
        for (int j = 1; j <= n; j++) {
            int mod = j % 4;
            if (i == 0 && mod == 2)
                cout << "*   ";
            else if (i == 1 && (mod == 1 || mod == 3))
                cout << "*   ";
            else if (i == 2 && mod == 0)
                cout << "*   ";
            else
                cout << "    ";
        }
        cout << endl;
    }

    return 0;
}
```

### Python

```python
n = 9

for i in range(3):
    row = ""
    for j in range(1, n + 1):
        mod = j % 4
        if i == 0 and mod == 2:
            row += "*   "
        elif i == 1 and mod in (1, 3):
            row += "*   "
        elif i == 2 and mod == 0:
            row += "*   "
        else:
            row += "    "
    print(row)
```

---

## Sample Output

```
    *               *               *   
*       *       *       *       *   
            *               *   
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n) — only 3 rows, so O(3 × n) = O(n) |
| Space | O(1) |

---

[⬅ Back to Index](0-index.md)
