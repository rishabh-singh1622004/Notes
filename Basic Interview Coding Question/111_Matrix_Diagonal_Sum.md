# 111 - Sum of Diagonal Elements

## Problem

Find the sum of the primary diagonal and secondary diagonal elements of a square matrix.

**Example:**
```
Matrix:
1  2  3
4  5  6
7  8  9

Primary diagonal (top-left to bottom-right): 1 + 5 + 9 = 15
Secondary diagonal (top-right to bottom-left): 3 + 5 + 7 = 15
```

---

## Logic

- **Primary diagonal:** Elements where `i == j` → `mat[i][i]`
- **Secondary diagonal:** Elements where `i + j == n - 1` → `mat[i][n - 1 - i]`
- If `n` is odd, the center element is shared — subtract it once if computing total of both diagonals.

---

## Code

### C

```c
#include <stdio.h>

#define N 3

int main() {
    int mat[N][N] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    int primarySum = 0, secondarySum = 0;

    for (int i = 0; i < N; i++) {
        primarySum += mat[i][i];
        secondarySum += mat[i][N - 1 - i];
    }

    printf("Primary diagonal sum: %d\n", primarySum);
    printf("Secondary diagonal sum: %d\n", secondarySum);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int mat[3][3] = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    int primarySum = 0, secondarySum = 0;
    int n = 3;

    for (int i = 0; i < n; i++) {
        primarySum += mat[i][i];
        secondarySum += mat[i][n - 1 - i];
    }

    cout << "Primary diagonal sum: " << primarySum << endl;
    cout << "Secondary diagonal sum: " << secondarySum << endl;

    return 0;
}
```

### Python

```python
mat = [[1, 2, 3],
       [4, 5, 6],
       [7, 8, 9]]

n = len(mat)
primary_sum = sum(mat[i][i] for i in range(n))
secondary_sum = sum(mat[i][n - 1 - i] for i in range(n))

print("Primary diagonal sum:", primary_sum)
print("Secondary diagonal sum:", secondary_sum)
```

---

## Sample Output

```
Primary diagonal sum: 15
Secondary diagonal sum: 15
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

Where `n` = size of the square matrix (n × n). Only one loop through the diagonal.

---

[⬅ Back to Index](0-index.md)
