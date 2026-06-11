# 103 – Alphabet / Character Pattern

## Problem

Print a right-angled triangle pattern using alphabets.

**Example (n = 5):**
```
A
A B
A B C
A B C D
A B C D E
```

---

## Logic

1. Outer loop runs from `1` to `n` (rows).
2. Inner loop runs from `0` to `i-1` — prints characters starting from `'A'`.
3. Character is computed as `'A' + j`.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n = 5;

    for (int i = 1; i <= n; i++) {
        for (int j = 0; j < i; j++)
            printf("%c ", 'A' + j);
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
        for (int j = 0; j < i; j++)
            cout << (char)('A' + j) << " ";
        cout << endl;
    }

    return 0;
}
```

### Python

```python
n = 5

for i in range(1, n + 1):
    for j in range(i):
        print(chr(ord('A') + j), end=" ")
    print()
```

---

## Sample Output

```
A 
A B 
A B C 
A B C D 
A B C D E 
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n²) |
| Space | O(1) |

---

[⬅ Back to Index](0-index.md)
