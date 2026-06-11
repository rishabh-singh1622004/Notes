# 062 - Remove Duplicates from an Array

## Problem

Remove duplicate elements from an array so each element appears only once.

**Example:**
- Input: `[1, 2, 2, 3, 4, 4, 5]`
- Output: `[1, 2, 3, 4, 5]`

---

## Logic

### For Sorted Array
1. Use two pointers — one for current position, one for checking next unique.
2. If current ≠ next → keep it.

### For Unsorted Array
1. Use a hash set to track seen elements.
2. Add only unseen elements to the result.

---

## Code

### C (Sorted Array)

```c
#include <stdio.h>

int removeDuplicates(int arr[], int n) {
    if (n == 0) return 0;

    int j = 0;
    for (int i = 1; i < n; i++) {
        if (arr[i] != arr[j]) {
            j++;
            arr[j] = arr[i];
        }
    }
    return j + 1;
}

int main() {
    int arr[] = {1, 2, 2, 3, 4, 4, 5};
    int n = sizeof(arr) / sizeof(arr[0]);

    int newSize = removeDuplicates(arr, n);

    printf("After removing duplicates: ");
    for (int i = 0; i < newSize; i++)
        printf("%d ", arr[i]);
    printf("\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {
    int arr[] = {1, 2, 2, 3, 4, 4, 5};
    int n = sizeof(arr) / sizeof(arr[0]);

    set<int> s(arr, arr + n);

    cout << "After removing duplicates: ";
    for (int val : s)
        cout << val << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
arr = [1, 2, 2, 3, 4, 4, 5]

# Preserving order
result = list(dict.fromkeys(arr))
print("After removing duplicates:", result)
```

---

## Sample Output

```
After removing duplicates: 1 2 3 4 5
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| Sorted (Two Pointer) | O(n) | O(1) |
| Unsorted (Hash Set) | O(n) | O(n) |

---

[⬅ Back to Index](README.md)
