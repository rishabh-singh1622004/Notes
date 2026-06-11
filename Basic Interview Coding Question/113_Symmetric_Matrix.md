# 113 - Check Symmetric Matrix

## Problem

Check whether a given square matrix is **symmetric**.

A matrix is symmetric if it is equal to its transpose: `A[i][j] == A[j][i]` for all `i, j`.

**Example:**
```
Symmetric:         Not Symmetric:
1  2  3            1  2  3
2  5  6            4  5  6
3  6  9            7  8  9
```

---

## Logic

1. The matrix must be square.
2. For every pair `(i, j)` where `i < j`:
   - Check if `mat[i][j] == mat[j][i]`.
3. If any pair doesn't match → **not symmetric**.

> We only need to check the upper triangle against the lower triangle.

---

## Code

### C

```c
#include <stdio.h>

#define N 3

int isSymmetric(int mat[N][N]) {
    for (int i = 0; i < N; i++)
        for (int j = i + 1; j < N; j++)
            if (mat[i][j] != mat[j][i])
                return 0;
    return 1;
}

int main() {
    int mat[N][N] = {{1, 2, 3}, {2, 5, 6}, {3, 6, 9}};

    if (isSymmetric(mat))
        printf("The matrix is Symmetric.\n");
    else
        printf("The matrix is NOT Symmetric.\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int mat[3][3] = {{1, 2, 3}, {2, 5, 6}, {3, 6, 9}};
    int n = 3;
    bool symmetric = true;

    for (int i = 0; i < n && symmetric; i++)
        for (int j = i + 1; j < n && symmetric; j++)
            if (mat[i][j] != mat[j][i])
                symmetric = false;

    if (symmetric)
        cout << "The matrix is Symmetric." << endl;
    else
        cout << "The matrix is NOT Symmetric." << endl;

    return 0;
}
```

### Python

```python
mat = [[1, 2, 3],
       [2, 5, 6],
       [3, 6, 9]]

n = len(mat)
is_symmetric = all(mat[i][j] == mat[j][i] for i in range(n) for j in range(i + 1, n))

print("The matrix is Symmetric." if is_symmetric else "The matrix is NOT Symmetric.")
```

---

## Sample Output

```
The matrix is Symmetric.
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n²) | O(1) |

Where `n` = size of the square matrix. We only check the upper triangle, but it's still O(n²/2) ≈ O(n²).

---

[⬅ Back to Index](0-index.md)
