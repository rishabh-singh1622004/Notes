# 107 - Add Two Matrices

## Problem

Add two matrices of the same dimensions and display the result.

**Example:**
```
Matrix A:        Matrix B:        Result:
1  2  3          10 11 12         11 13 15
4  5  6          13 14 15         17 19 21
7  8  9          16 17 18         23 25 27
```

---

## Logic

1. Both matrices must have the same number of rows and columns.
2. Loop through each element `(i, j)`.
3. Add corresponding elements: `C[i][j] = A[i][j] + B[i][j]`.

---

## Code

### C

```c
#include <stdio.h>

#define ROWS 3
#define COLS 3

void addMatrices(int a[ROWS][COLS], int b[ROWS][COLS], int result[ROWS][COLS]) {
    for (int i = 0; i < ROWS; i++)
        for (int j = 0; j < COLS; j++)
            result[i][j] = a[i][j] + b[i][j];
}

void printMatrix(int mat[ROWS][COLS]) {
    for (int i = 0; i < ROWS; i++) {
        for (int j = 0; j < COLS; j++)
            printf("%d ", mat[i][j]);
        printf("\n");
    }
}

int main() {
    int a[ROWS][COLS] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    int b[ROWS][COLS] = {{10, 11, 12}, {13, 14, 15}, {16, 17, 18}};
    int result[ROWS][COLS];

    addMatrices(a, b, result);

    printf("Sum of matrices:\n");
    printMatrix(result);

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
    int a[ROWS][COLS] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    int b[ROWS][COLS] = {{10, 11, 12}, {13, 14, 15}, {16, 17, 18}};
    int result[ROWS][COLS];

    for (int i = 0; i < ROWS; i++)
        for (int j = 0; j < COLS; j++)
            result[i][j] = a[i][j] + b[i][j];

    cout << "Sum of matrices:" << endl;
    for (int i = 0; i < ROWS; i++) {
        for (int j = 0; j < COLS; j++)
            cout << result[i][j] << " ";
        cout << endl;
    }

    return 0;
}
```

### Python

```python
a = [[1, 2, 3],
     [4, 5, 6],
     [7, 8, 9]]

b = [[10, 11, 12],
     [13, 14, 15],
     [16, 17, 18]]

result = [[a[i][j] + b[i][j] for j in range(len(a[0]))] for i in range(len(a))]

print("Sum of matrices:")
for row in result:
    print(row)
```

---

## Sample Output

```
Sum of matrices:
11 13 15
17 19 21
23 25 27
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(r × c) | O(r × c) |

Where `r` = number of rows, `c` = number of columns.

---

[⬅ Back to Index](0-index.md)
