# 054 - Find Smallest Element in an Array

## Problem

Find the smallest (minimum) element in a given array.

**Example:**
- Input: `[12, 35, 1, 10, 34, 1]`
- Output: `1`

---

## Logic

1. Assume the first element is the smallest.
2. Loop through the array.
3. If any element is smaller than the current smallest, update it.

---

## Code

### C

```c
#include <stdio.h>

int findSmallest(int arr[], int n) {
    int min = arr[0];
    for (int i = 1; i < n; i++) {
        if (arr[i] < min)
            min = arr[i];
    }
    return min;
}

int main() {
    int arr[] = {12, 35, 1, 10, 34, 1};
    int n = sizeof(arr) / sizeof(arr[0]);

    printf("Smallest element: %d\n", findSmallest(arr, n));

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

    int minVal = arr[0];
    for (int i = 1; i < n; i++) {
        if (arr[i] < minVal)
            minVal = arr[i];
    }

    cout << "Smallest element: " << minVal << endl;

    return 0;
}
```

### Python

```python
arr = [12, 35, 1, 10, 34, 1]

smallest = min(arr)
print("Smallest element:", smallest)
```

---

## Sample Output

```
Smallest element: 1
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
