# 072 - Find Maximum Subarray Sum (Kadane's Algorithm)

## Problem

Find the contiguous subarray with the largest sum.

**Example:**
- Input: `[-2, 1, -3, 4, -1, 2, 1, -5, 4]`
- Output: `6` (subarray: `[4, -1, 2, 1]`)

---

## Logic (Kadane's Algorithm)

1. Initialize `maxSum = arr[0]` and `currentSum = arr[0]`.
2. Traverse from index 1:
   - `currentSum = max(arr[i], currentSum + arr[i])`
   - If `currentSum > maxSum` → update `maxSum`.
3. At the end, `maxSum` has the answer.

**Key idea:** At each position, decide whether to extend the previous subarray or start a new one.

---

## Code

### C

```c
#include <stdio.h>

int kadane(int arr[], int n) {
    int maxSum = arr[0];
    int currentSum = arr[0];

    for (int i = 1; i < n; i++) {
        if (currentSum + arr[i] > arr[i])
            currentSum = currentSum + arr[i];
        else
            currentSum = arr[i];

        if (currentSum > maxSum)
            maxSum = currentSum;
    }
    return maxSum;
}

int main() {
    int arr[] = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    int n = sizeof(arr) / sizeof(arr[0]);

    printf("Maximum subarray sum: %d\n", kadane(arr, n));

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

int kadane(int arr[], int n) {
    int maxSum = arr[0];
    int currentSum = arr[0];

    for (int i = 1; i < n; i++) {
        currentSum = max(arr[i], currentSum + arr[i]);
        maxSum = max(maxSum, currentSum);
    }
    return maxSum;
}

int main() {
    int arr[] = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    int n = sizeof(arr) / sizeof(arr[0]);

    cout << "Maximum subarray sum: " << kadane(arr, n) << endl;

    return 0;
}
```

### Python

```python
def kadane(arr):
    max_sum = arr[0]
    current_sum = arr[0]

    for i in range(1, len(arr)):
        current_sum = max(arr[i], current_sum + arr[i])
        max_sum = max(max_sum, current_sum)

    return max_sum

arr = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
print("Maximum subarray sum:", kadane(arr))
```

---

## Sample Output

```
Maximum subarray sum: 6
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

> This is one of the most important interview algorithms — very commonly asked!

---

[⬅ Back to Index](README.md)
