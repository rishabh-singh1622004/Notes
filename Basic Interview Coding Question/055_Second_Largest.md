# 055 - Find Second Largest Element

## Problem

Find the second largest element in an array.

**Example:**
- Input: `[12, 35, 1, 10, 34, 1]`
- Output: `34`

---

## Logic

1. Initialize `first = -∞` and `second = -∞`.
2. Traverse the array:
   - If current element > `first` → update `second = first`, then `first = current`.
   - Else if current element > `second` and current ≠ `first` → update `second = current`.

---

## Code

### C

```c
#include <stdio.h>
#include <limits.h>

int main() {
    int arr[] = {12, 35, 1, 10, 34, 1};
    int n = sizeof(arr) / sizeof(arr[0]);

    int first = INT_MIN, second = INT_MIN;

    for (int i = 0; i < n; i++) {
        if (arr[i] > first) {
            second = first;
            first = arr[i];
        } else if (arr[i] > second && arr[i] != first) {
            second = arr[i];
        }
    }

    if (second == INT_MIN)
        printf("No second largest element\n");
    else
        printf("Second largest: %d\n", second);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <climits>
using namespace std;

int main() {
    int arr[] = {12, 35, 1, 10, 34, 1};
    int n = sizeof(arr) / sizeof(arr[0]);

    int first = INT_MIN, second = INT_MIN;

    for (int i = 0; i < n; i++) {
        if (arr[i] > first) {
            second = first;
            first = arr[i];
        } else if (arr[i] > second && arr[i] != first) {
            second = arr[i];
        }
    }

    if (second == INT_MIN)
        cout << "No second largest element" << endl;
    else
        cout << "Second largest: " << second << endl;

    return 0;
}
```

### Python

```python
arr = [12, 35, 1, 10, 34, 1]

first = second = float('-inf')

for num in arr:
    if num > first:
        second = first
        first = num
    elif num > second and num != first:
        second = num

if second == float('-inf'):
    print("No second largest element")
else:
    print("Second largest:", second)
```

---

## Sample Output

```
Second largest: 34
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

> Single pass — better than sorting which takes O(n log n).

---

[⬅ Back to Index](README.md)
