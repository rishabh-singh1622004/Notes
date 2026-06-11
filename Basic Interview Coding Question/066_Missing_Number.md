# 066 - Find Missing Number in Array (1 to N)

## Problem

Given an array containing `n-1` numbers from 1 to N, find the one missing number.

**Example:**
- Input: `[1, 2, 4, 5, 6]` (N = 6)
- Output: `3`

---

## Logic

### Method 1: Sum Formula
1. Expected sum = `N × (N + 1) / 2`
2. Actual sum = sum of all array elements.
3. Missing number = Expected sum - Actual sum.

### Method 2: XOR
XOR all numbers from 1 to N, then XOR with all array elements. Result is the missing number.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int arr[] = {1, 2, 4, 5, 6};
    int n = 5;   // array size
    int N = 6;   // numbers should be 1 to N

    int expectedSum = N * (N + 1) / 2;
    int actualSum = 0;

    for (int i = 0; i < n; i++)
        actualSum += arr[i];

    printf("Missing number: %d\n", expectedSum - actualSum);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {1, 2, 4, 5, 6};
    int n = 5;
    int N = 6;

    int expectedSum = N * (N + 1) / 2;
    int actualSum = 0;

    for (int i = 0; i < n; i++)
        actualSum += arr[i];

    cout << "Missing number: " << expectedSum - actualSum << endl;

    return 0;
}
```

### Python

```python
arr = [1, 2, 4, 5, 6]
N = 6

expected_sum = N * (N + 1) // 2
actual_sum = sum(arr)

print("Missing number:", expected_sum - actual_sum)
```

---

## Sample Output

```
Missing number: 3
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| Sum Formula | O(n) | O(1) |
| XOR Method | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
