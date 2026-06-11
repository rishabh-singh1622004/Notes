# 093 – Right Triangle Star Pattern

## Problem

Print a right-angled triangle pattern using stars (`*`) for `n` rows.

**Example (n = 5):**
```
*
* *
* * *
* * * *
* * * * *
```

---

## Logic

1. Use two nested loops.
2. Outer loop runs from `1` to `n` (rows).
3. Inner loop runs from `1` to `i` (columns) — prints stars equal to current row number.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n = 5;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++)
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

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++)
            cout << "* ";
        cout << endl;
    }

    return 0;
}
```

### Python

```python
n = 5

for i in range(1, n + 1):
    print("* " * i)
```

---

## Sample Output

```
* 
* * 
* * * 
* * * * 
* * * * * 
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n²) |
| Space | O(1) |

---

[⬅ Back to Index](0-index.md)
