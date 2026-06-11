# 068 - Check if Array is Sorted

## Problem

Check whether a given array is sorted in ascending order.

**Example:**
- Input: `[1, 2, 3, 4, 5]` → Output: `Sorted`
- Input: `[1, 3, 2, 4, 5]` → Output: `Not Sorted`

---

## Logic

1. Loop through the array from index 0 to n-2.
2. If any element is greater than the next element → Not Sorted.
3. If the loop completes → Sorted.

---

## Code

### C

```c
#include <stdio.h>

int isSorted(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        if (arr[i] > arr[i + 1])
            return 0;
    }
    return 1;
}

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int n = sizeof(arr) / sizeof(arr[0]);

    if (isSorted(arr, n))
        printf("Array is Sorted\n");
    else
        printf("Array is Not Sorted\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

bool isSorted(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        if (arr[i] > arr[i + 1])
            return false;
    }
    return true;
}

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int n = sizeof(arr) / sizeof(arr[0]);

    if (isSorted(arr, n))
        cout << "Array is Sorted" << endl;
    else
        cout << "Array is Not Sorted" << endl;

    return 0;
}
```

### Python

```python
arr = [1, 2, 3, 4, 5]

is_sorted = all(arr[i] <= arr[i + 1] for i in range(len(arr) - 1))

if is_sorted:
    print("Array is Sorted")
else:
    print("Array is Not Sorted")
```

---

## Sample Output

```
Array is Sorted
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
