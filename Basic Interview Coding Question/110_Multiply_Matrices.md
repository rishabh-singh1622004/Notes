# 110 - Multiply Two Matrices

## Problem

Multiply two matrices and display the result.

**Rule:** Number of columns of Matrix A must equal number of rows of Matrix B.  
If A is `m × n` and B is `n × p`, the result is `m × p`.

**Example:**
```
A (2×3):         B (3×2):         Result (2×2):
1  2  3          7   8            58   64
4  5  6          9  10            139  154
                 11  12
```

---

## Logic

1. For each element `C[i][j]` in the result matrix:
   - `C[i][j] = sum of A[i][k] * B[k][j]` for all `k` from `0` to `n-1`.
2. This requires three nested loops: one for rows of A, one for columns of B, and one for the dot product.

---

## Code

### C

```c
#include <stdio.h>

#define R1 2
#define C1 3
#define R2 3
#define C2 2

void multiply(int a[R1][C1], int b[R2][C2], int result[R1][C2]) {
    for (int i = 0; i < R1; i++) {
        for (int j = 0; j < C2; j++) {
            result[i][j] = 0;
            for (int k = 0; k < C1; k++)
                result[i][j] += a[i][k] * b[k][j];
        }
    }
}

int main() {
    int a[R1][C1] = {{1, 2, 3}, {4, 5, 6}};
    int b[R2][C2] = {{7, 8}, {9, 10}, {11, 12}};
    int result[R1][C2];

    multiply(a, b, result);

    printf("Product of matrices:\n");
    for (int i = 0; i < R1; i++) {
        for (int j = 0; j < C2; j++)
            printf("%d ", result[i][j]);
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
    int a[2][3] = {{1, 2, 3}, {4, 5, 6}};
    int b[3][2] = {{7, 8}, {9, 10}, {11, 12}};
    int result[2][2] = {0};

    for (int i = 0; i < 2; i++)
        for (int j = 0; j < 2; j++)
            for (int k = 0; k < 3; k++)
                result[i][j] += a[i][k] * b[k][j];

    cout << "Product of matrices:" << endl;
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++)
            cout << result[i][j] << " ";
        cout << endl;
    }

    return 0;
}
```

### Python

```python
a = [[1, 2, 3],
     [4, 5, 6]]

b = [[7, 8],
     [9, 10],
     [11, 12]]

rows_a, cols_a = len(a), len(a[0])
cols_b = len(b[0])

result = [[sum(a[i][k] * b[k][j] for k in range(cols_a)) for j in range(cols_b)] for i in range(rows_a)]

print("Product of matrices:")
for row in result:
    print(row)
```

---

## Sample Output

```
Product of matrices:
58 64
139 154
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(m × n × p) | O(m × p) |

Where A is `m × n` and B is `n × p`.

---

[⬅ Back to Index](0-index.md)
