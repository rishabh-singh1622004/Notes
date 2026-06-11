# 094 – Inverted Right Triangle Pattern

## Problem

Print an inverted right-angled triangle pattern using stars (`*`) for `n` rows.

**Example (n = 5):**
```
* * * * *
* * * *
* * *
* *
*
```

---

## Logic

1. Outer loop runs from `n` down to `1`.
2. Inner loop prints stars equal to the current value of `i`.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n = 5;

    for (int i = n; i >= 1; i--) {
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

    for (int i = n; i >= 1; i--) {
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

for i in range(n, 0, -1):
    print("* " * i)
```

---

## Sample Output

```
* * * * * 
* * * * 
* * * 
* * 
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
