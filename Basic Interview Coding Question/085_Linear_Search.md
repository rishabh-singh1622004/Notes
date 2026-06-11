# 085 – Linear Search

## Problem
Search for a target element in an array by checking each element one by one from left to right.

**Example:**
```
Array: [5, 3, 8, 1, 9, 2]
Target: 8
Output: Found at index 2
```

---

## Logic

1. Start from the first element.
2. Compare each element with the target.
3. If match found → return the index.
4. If end of array reached → element not found.

> Linear Search works on both **sorted and unsorted** arrays.

---

## Code

### C
```c
#include <stdio.h>

int linearSearch(int arr[], int n, int target) {
    for (int i = 0; i < n; i++) {
        if (arr[i] == target)
            return i;
    }
    return -1;
}

int main() {
    int arr[] = {5, 3, 8, 1, 9, 2};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 8;

    int result = linearSearch(arr, n, target);

    if (result != -1)
        printf("Found at index %d\n", result);
    else
        printf("Not found\n");

    return 0;
}
```

### C++
```cpp
#include <iostream>
using namespace std;

int linearSearch(int arr[], int n, int target) {
    for (int i = 0; i < n; i++) {
        if (arr[i] == target)
            return i;
    }
    return -1;
}

int main() {
    int arr[] = {5, 3, 8, 1, 9, 2};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 8;

    int result = linearSearch(arr, n, target);

    if (result != -1)
        cout << "Found at index " << result << endl;
    else
        cout << "Not found" << endl;

    return 0;
}
```

### Python
```python
def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i
    return -1

arr = [5, 3, 8, 1, 9, 2]
target = 8

result = linear_search(arr, target)

if result != -1:
    print(f"Found at index {result}")
else:
    print("Not found")
```

---

## Sample Output
```
Found at index 2
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time (Best) | O(1) — found at first position |
| Time (Worst) | O(n) — found at last or not found |
| Time (Average) | O(n) |
| Space | O(1) |

---

## When to Use

| Situation | Use Linear Search? |
|-----------|-------------------|
| Array is unsorted | ✅ Yes |
| Array is small | ✅ Yes |
| Array is sorted & large | ❌ Use Binary Search |
| Need simplest approach | ✅ Yes |

---

[⬅ Back to Index](0-index.md)
