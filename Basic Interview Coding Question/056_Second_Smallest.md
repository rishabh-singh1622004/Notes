# 056 - Find Second Smallest Element

## Problem

Find the second smallest element in an array.

**Example:**
- Input: `[12, 35, 1, 10, 34, 5]`
- Output: `5`

---

## Logic

1. Initialize `first = ∞` and `second = ∞`.
2. Traverse the array:
   - If current element < `first` → update `second = first`, then `first = current`.
   - Else if current element < `second` and current ≠ `first` → update `second = current`.

---

## Code

### C

```c
#include <stdio.h>
#include <limits.h>

int main() {
    int arr[] = {12, 35, 1, 10, 34, 5};
    int n = sizeof(arr) / sizeof(arr[0]);

    int first = INT_MAX, second = INT_MAX;

    for (int i = 0; i < n; i++) {
        if (arr[i] < first) {
            second = first;
            first = arr[i];
        } else if (arr[i] < second && arr[i] != first) {
            second = arr[i];
        }
    }

    if (second == INT_MAX)
        printf("No second smallest element\n");
    else
        printf("Second smallest: %d\n", second);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <climits>
using namespace std;

int main() {
    int arr[] = {12, 35, 1, 10, 34, 5};
    int n = sizeof(arr) / sizeof(arr[0]);

    int first = INT_MAX, second = INT_MAX;

    for (int i = 0; i < n; i++) {
        if (arr[i] < first) {
            second = first;
            first = arr[i];
        } else if (arr[i] < second && arr[i] != first) {
            second = arr[i];
        }
    }

    if (second == INT_MAX)
        cout << "No second smallest element" << endl;
    else
        cout << "Second smallest: " << second << endl;

    return 0;
}
```

### Python

```python
arr = [12, 35, 1, 10, 34, 5]

first = second = float('inf')

for num in arr:
    if num < first:
        second = first
        first = num
    elif num < second and num != first:
        second = num

if second == float('inf'):
    print("No second smallest element")
else:
    print("Second smallest:", second)
```

---

## Sample Output

```
Second smallest: 5
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
