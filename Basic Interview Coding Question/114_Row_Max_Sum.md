# 114 - Find Row with Maximum Sum

## Problem

Find which row in a matrix has the maximum sum of its elements.

**Example:**
```
Matrix:
1  2  3       → Sum = 6
4  5  6       → Sum = 15
7  8  9       → Sum = 24  ← Maximum

Row with maximum sum: Row 3 (sum = 24)
```

---

## Logic

1. Calculate the sum of each row.
2. Track the maximum sum and its row index.
3. Return the row index (and optionally the sum).

---

## Code

### C

```c
#include <stdio.h>

#define ROWS 3
#define COLS 3

int main() {
    int mat[ROWS][COLS] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    int maxSum = 0, maxRow = 0;

    for (int i = 0; i < ROWS; i++) {
        int sum = 0;
        for (int j = 0; j < COLS; j++)
            sum += mat[i][j];

        if (i == 0 || sum > maxSum) {
            maxSum = sum;
            maxRow = i;
        }
    }

    printf("Row with maximum sum: Row %d (sum = %d)\n", maxRow + 1, maxSum);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int mat[3][3] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    int maxSum = 0, maxRow = 0;

    for (int i = 0; i < 3; i++) {
        int sum = 0;
        for (int j = 0; j < 3; j++)
            sum += mat[i][j];

        if (i == 0 || sum > maxSum) {
            maxSum = sum;
            maxRow = i;
        }
    }

    cout << "Row with maximum sum: Row " << maxRow + 1 << " (sum = " << maxSum << ")" << endl;

    return 0;
}
```

### Python

```python
mat = [[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]]

row_sums = [sum(row) for row in mat]
max_row = row_sums.index(max(row_sums))

print(f"Row with maximum sum: Row {max_row + 1} (sum = {row_sums[max_row]})")
```

---

## Sample Output

```
Row with maximum sum: Row 3 (sum = 24)
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(r × c) | O(1) |

Where `r` = rows, `c` = columns. (Python version uses O(r) for `row_sums` list.)

---

[⬅ Back to Index](0-index.md)
