# 112 - Check Identity Matrix

## Problem

Check whether a given square matrix is an **Identity Matrix**.

An identity matrix has `1` on the main diagonal and `0` everywhere else.

**Example:**
```
Identity:          Not Identity:
1  0  0            1  0  0
0  1  0            0  2  0
0  0  1            0  0  1
```

---

## Logic

1. The matrix must be square (rows == columns).
2. For each element `mat[i][j]`:
   - If `i == j` → it must be `1`.
   - If `i != j` → it must be `0`.
3. If any element violates the rule, it is **not** an identity matrix.

---

## Code

### C

```c
#include <stdio.h>

#define N 3

int isIdentity(int mat[N][N]) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) {
            if (i == j && mat[i][j] != 1) return 0;
            if (i != j && mat[i][j] != 0) return 0;
        }
    return 1;
}

int main() {
    int mat[N][N] = {{1, 0, 0}, {0, 1, 0}, {0, 0, 1}};

    if (isIdentity(mat))
        printf("It is an Identity Matrix.\n");
    else
        printf("It is NOT an Identity Matrix.\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int mat[3][3] = {{1, 0, 0}, {0, 1, 0}, {0, 0, 1}};
    int n = 3;
    bool identity = true;

    for (int i = 0; i < n && identity; i++)
        for (int j = 0; j < n && identity; j++) {
            if (i == j && mat[i][j] != 1) identity = false;
            if (i != j && mat[i][j] != 0) identity = false;
        }

    if (identity)
        cout << "It is an Identity Matrix." << endl;
    else
        cout << "It is NOT an Identity Matrix." << endl;

    return 0;
}
```

### Python

```python
mat = [[1, 0, 0],
       [0, 1, 0],
       [0, 0, 1]]

n = len(mat)
is_identity = all(
    mat[i][j] == (1 if i == j else 0)
    for i in range(n) for j in range(n)
)

print("It is an Identity Matrix." if is_identity else "It is NOT an Identity Matrix.")
```

---

## Sample Output

```
It is an Identity Matrix.
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n²) | O(1) |

Where `n` = size of the square matrix.

---

[⬅ Back to Index](0-index.md)
