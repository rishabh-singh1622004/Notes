# 100 – Number Triangle Pattern

## Problem

Print a right-angled triangle pattern using numbers for `n` rows.

**Example (n = 5):**
```
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
```

---

## Logic

1. Outer loop runs from `1` to `n` (rows).
2. Inner loop runs from `1` to `i` — prints numbers from 1 to the current row number.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n = 5;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++)
            printf("%d ", j);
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
            cout << j << " ";
        cout << endl;
    }

    return 0;
}
```

### Python

```python
n = 5

for i in range(1, n + 1):
    for j in range(1, i + 1):
        print(j, end=" ")
    print()
```

---

## Sample Output

```
1 
1 2 
1 2 3 
1 2 3 4 
1 2 3 4 5 
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n²) |
| Space | O(1) |

---

[⬅ Back to Index](0-index.md)
