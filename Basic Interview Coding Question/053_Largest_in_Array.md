# 053 - Find Largest Element in an Array

## Problem

Find the largest (maximum) element in a given array.

**Example:**
- Input: `[12, 35, 1, 10, 34, 1]`
- Output: `35`

---

## Logic

1. Assume the first element is the largest.
2. Loop through the array.
3. If any element is greater than the current largest, update it.

---

## Code

### C

```c
#include <stdio.h>

int findLargest(int arr[], int n) {
    int max = arr[0];
    for (int i = 1; i < n; i++) {
        if (arr[i] > max)
            max = arr[i];
    }
    return max;
}

int main() {
    int arr[] = {12, 35, 1, 10, 34, 1};
    int n = sizeof(arr) / sizeof(arr[0]);

    printf("Largest element: %d\n", findLargest(arr, n));

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {12, 35, 1, 10, 34, 1};
    int n = sizeof(arr) / sizeof(arr[0]);

    int maxVal = arr[0];
    for (int i = 1; i < n; i++) {
        if (arr[i] > maxVal)
            maxVal = arr[i];
    }

    cout << "Largest element: " << maxVal << endl;

    return 0;
}
```

### Python

```python
arr = [12, 35, 1, 10, 34, 1]

largest = max(arr)
print("Largest element:", largest)
```

---

## Sample Output

```
Largest element: 35
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
