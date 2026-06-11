# 109 - Transpose of a Matrix

## Problem

Find the transpose of a given matrix (convert rows into columns).

**Example:**
```
Original:         Transpose:
1  2  3           1  4  7
4  5  6           2  5  8
7  8  9           3  6  9
```

---

## Logic

1. Create a new matrix where `T[j][i] = A[i][j]`.
2. Rows of the original become columns of the transpose and vice versa.
3. For an `m × n` matrix, the transpose is `n × m`.

---

## Code

### C

```c
#include <stdio.h>

#define ROWS 3
#define COLS 3

void transpose(int mat[ROWS][COLS], int trans[COLS][ROWS]) {
    for (int i = 0; i < ROWS; i++)
        for (int j = 0; j < COLS; j++)
            trans[j][i] = mat[i][j];
}

void printMatrix(int mat[][COLS], int rows) {
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < COLS; j++)
            printf("%d ", mat[i][j]);
        printf("\n");
    }
}

int main() {
    int mat[ROWS][COLS] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    int trans[COLS][ROWS];

    transpose(mat, trans);

    printf("Original matrix:\n");
    printMatrix(mat, ROWS);

    printf("\nTranspose:\n");
    printMatrix(trans, COLS);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

#define ROWS 3
#define COLS 3

int main() {
    int mat[ROWS][COLS] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    int trans[COLS][ROWS];

    for (int i = 0; i < ROWS; i++)
        for (int j = 0; j < COLS; j++)
            trans[j][i] = mat[i][j];

    cout << "Original matrix:" << endl;
    for (int i = 0; i < ROWS; i++) {
        for (int j = 0; j < COLS; j++)
            cout << mat[i][j] << " ";
        cout << endl;
    }

    cout << "\nTranspose:" << endl;
    for (int i = 0; i < COLS; i++) {
        for (int j = 0; j < ROWS; j++)
            cout << trans[i][j] << " ";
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

trans = [[mat[j][i] for j in range(len(mat))] for i in range(len(mat[0]))]

print("Original matrix:")
for row in mat:
    print(row)

print("\nTranspose:")
for row in trans:
    print(row)
```

---

## Sample Output

```
Original matrix:
1 2 3
4 5 6
7 8 9

Transpose:
1 4 7
2 5 8
3 6 9
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(r × c) | O(r × c) |

Where `r` = number of rows, `c` = number of columns.

---

[⬅ Back to Index](0-index.md)
