# 115 - Rotate Matrix by 90 Degrees

## Problem

Rotate a given `n × n` matrix by **90 degrees clockwise**.

**Example:**
```
Original:         After 90° Clockwise:
1  2  3           7  4  1
4  5  6           8  5  2
7  8  9           9  6  3
```

---

## Logic

### Method: Transpose + Reverse Each Row

1. **Transpose** the matrix: swap `mat[i][j]` with `mat[j][i]`.
2. **Reverse each row**.

This gives a 90° clockwise rotation.

```
Step 1 - Transpose:     Step 2 - Reverse rows:
1  4  7                 7  4  1
2  5  8                 8  5  2
3  6  9                 9  6  3
```

> For **anti-clockwise (90° left):** Transpose + Reverse each **column** (or Reverse rows + Transpose).

---

## Code

### C

```c
#include <stdio.h>

#define N 3

void rotate90(int mat[N][N]) {
    // Step 1: Transpose
    for (int i = 0; i < N; i++)
        for (int j = i + 1; j < N; j++) {
            int temp = mat[i][j];
            mat[i][j] = mat[j][i];
            mat[j][i] = temp;
        }

    // Step 2: Reverse each row
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N / 2; j++) {
            int temp = mat[i][j];
            mat[i][j] = mat[i][N - 1 - j];
            mat[i][N - 1 - j] = temp;
        }
}

void printMatrix(int mat[N][N]) {
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++)
            printf("%d ", mat[i][j]);
        printf("\n");
    }
}

int main() {
    int mat[N][N] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};

    printf("Original matrix:\n");
    printMatrix(mat);

    rotate90(mat);

    printf("\nAfter 90° clockwise rotation:\n");
    printMatrix(mat);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

#define N 3

int main() {
    int mat[N][N] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};

    cout << "Original matrix:" << endl;
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++)
            cout << mat[i][j] << " ";
        cout << endl;
    }

    // Transpose
    for (int i = 0; i < N; i++)
        for (int j = i + 1; j < N; j++)
            swap(mat[i][j], mat[j][i]);

    // Reverse each row
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N / 2; j++)
            swap(mat[i][j], mat[i][N - 1 - j]);

    cout << "\nAfter 90° clockwise rotation:" << endl;
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++)
            cout << mat[i][j] << " ";
        cout << endl;
    }

    return 0;
}
```

### Python

```python
mat = [[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]]

print("Original matrix:")
for row in mat:
    print(row)

n = len(mat)

# Transpose
for i in range(n):
    for j in range(i + 1, n):
        mat[i][j], mat[j][i] = mat[j][i], mat[i][j]

# Reverse each row
for i in range(n):
    mat[i].reverse()

print("\nAfter 90° clockwise rotation:")
for row in mat:
    print(row)
```

---

## Sample Output

```
Original matrix:
1 2 3
4 5 6
7 8 9

After 90° clockwise rotation:
7 4 1
8 5 2
9 6 3
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n²) | O(1) |

**In-place** rotation — no extra matrix needed.

---

[⬅ Back to Index](0-index.md)
