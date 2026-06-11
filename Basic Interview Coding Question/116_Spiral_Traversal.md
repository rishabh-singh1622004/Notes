# 116 - Spiral Traversal of Matrix

## Problem

Print all elements of a matrix in **spiral order** (clockwise from outside to inside).

**Example:**
```
Matrix:
1   2   3   4
5   6   7   8
9  10  11  12
13  14  15  16

Spiral order: 1 2 3 4 8 12 16 15 14 13 9 5 6 7 11 10
```

---

## Logic

Use four boundaries and shrink them after each direction:
1. **Top row** → move left to right, then increment `top`.
2. **Right column** → move top to bottom, then decrement `right`.
3. **Bottom row** → move right to left, then decrement `bottom`.
4. **Left column** → move bottom to top, then increment `left`.

Repeat until all elements are visited.

```
→ → → →
        ↓
← ← ← ←
↑
  → → →
```

---

## Code

### C

```c
#include <stdio.h>

#define ROWS 4
#define COLS 4

void spiralTraversal(int mat[ROWS][COLS]) {
    int top = 0, bottom = ROWS - 1;
    int left = 0, right = COLS - 1;

    while (top <= bottom && left <= right) {
        // Traverse top row
        for (int i = left; i <= right; i++)
            printf("%d ", mat[top][i]);
        top++;

        // Traverse right column
        for (int i = top; i <= bottom; i++)
            printf("%d ", mat[i][right]);
        right--;

        // Traverse bottom row
        if (top <= bottom) {
            for (int i = right; i >= left; i--)
                printf("%d ", mat[bottom][i]);
            bottom--;
        }

        // Traverse left column
        if (left <= right) {
            for (int i = bottom; i >= top; i--)
                printf("%d ", mat[i][left]);
            left++;
        }
    }
    printf("\n");
}

int main() {
    int mat[ROWS][COLS] = {
        {1, 2, 3, 4},
        {5, 6, 7, 8},
        {9, 10, 11, 12},
        {13, 14, 15, 16}
    };

    printf("Spiral traversal:\n");
    spiralTraversal(mat);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int mat[4][4] = {
        {1, 2, 3, 4},
        {5, 6, 7, 8},
        {9, 10, 11, 12},
        {13, 14, 15, 16}
    };

    int rows = 4, cols = 4;
    int top = 0, bottom = rows - 1;
    int left = 0, right = cols - 1;

    cout << "Spiral traversal:" << endl;

    while (top <= bottom && left <= right) {
        for (int i = left; i <= right; i++)
            cout << mat[top][i] << " ";
        top++;

        for (int i = top; i <= bottom; i++)
            cout << mat[i][right] << " ";
        right--;

        if (top <= bottom) {
            for (int i = right; i >= left; i--)
                cout << mat[bottom][i] << " ";
            bottom--;
        }

        if (left <= right) {
            for (int i = bottom; i >= top; i--)
                cout << mat[i][left] << " ";
            left++;
        }
    }
    cout << endl;

    return 0;
}
```

### Python

```python
mat = [
    [1, 2, 3, 4],
    [5, 6, 7, 8],
    [9, 10, 11, 12],
    [13, 14, 15, 16]
]

def spiral_traversal(matrix):
    result = []
    top, bottom = 0, len(matrix) - 1
    left, right = 0, len(matrix[0]) - 1

    while top <= bottom and left <= right:
        # Top row
        for i in range(left, right + 1):
            result.append(matrix[top][i])
        top += 1

        # Right column
        for i in range(top, bottom + 1):
            result.append(matrix[i][right])
        right -= 1

        # Bottom row
        if top <= bottom:
            for i in range(right, left - 1, -1):
                result.append(matrix[bottom][i])
            bottom -= 1

        # Left column
        if left <= right:
            for i in range(bottom, top - 1, -1):
                result.append(matrix[i][left])
            left += 1

    return result

print("Spiral traversal:")
print(spiral_traversal(mat))
```

---

## Sample Output

```
Spiral traversal:
1 2 3 4 8 12 16 15 14 13 9 5 6 7 11 10
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(r × c) | O(1)* |

Where `r` = rows, `c` = columns. Every element is visited exactly once.

*C/C++ print directly (O(1) extra space). Python stores in a list (O(r × c) space for result).

---

[⬅ Back to Index](0-index.md)
