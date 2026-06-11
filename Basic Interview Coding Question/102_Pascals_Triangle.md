# 102 – Pascal's Triangle

## Problem

Print Pascal's Triangle for `n` rows. Each number is the sum of the two numbers directly above it.

**Example (n = 5):**
```
        1
      1   1
    1   2   1
  1   3   3   1
1   4   6   4   1
```

---

## Logic

1. Each row starts and ends with `1`.
2. Inner elements: `value = previousRow[j-1] + previousRow[j]`.
3. Or use the formula: `C(row, col) = C(row, col-1) * (row - col) / col`.

**Efficient approach:** Compute each element from the previous one in the same row using:
```
element = element * (i - j) / j
```

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n = 5;

    for (int i = 0; i < n; i++) {
        // Leading spaces
        for (int s = 0; s < n - i - 1; s++)
            printf("    ");

        int val = 1;
        for (int j = 0; j <= i; j++) {
            printf("%4d    ", val);
            val = val * (i - j) / (j + 1);
        }
        printf("\n");
    }

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    int n = 5;

    for (int i = 0; i < n; i++) {
        // Leading spaces
        for (int s = 0; s < n - i - 1; s++)
            cout << "    ";

        int val = 1;
        for (int j = 0; j <= i; j++) {
            cout << setw(4) << val << "    ";
            val = val * (i - j) / (j + 1);
        }
        cout << endl;
    }

    return 0;
}
```

### Python

```python
n = 5

for i in range(n):
    print("    " * (n - i - 1), end="")
    val = 1
    for j in range(i + 1):
        print(f"{val:>4}    ", end="")
        val = val * (i - j) // (j + 1)
    print()
```

---

## Sample Output

```
                   1    
               1       1    
           1       2       1    
       1       3       3       1    
   1       4       6       4       1    
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n²) |
| Space | O(1) — no extra array needed |

---

## Note

Using the multiplicative formula avoids computing factorials, making each element O(1) to calculate.

---

[⬅ Back to Index](0-index.md)
