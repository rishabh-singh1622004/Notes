# 127 – Binary Search Using Recursion

## Problem

Search for a target element in a **sorted array** using recursive binary search.

**Example:**
```
Array: [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
Target: 23
Output: Found at index 5
```

---

## Logic

1. **Base case:** If `low > high`, element is not found → return `-1`.
2. Find the middle index: `mid = (low + high) / 2`.
3. If `arr[mid] == target` → found, return `mid`.
4. If `target < arr[mid]` → search in the **left half** → recurse with `high = mid - 1`.
5. If `target > arr[mid]` → search in the **right half** → recurse with `low = mid + 1`.

### How it works:

```
arr = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91], target = 23

Step 1: low=0, high=9, mid=4 → arr[4]=16 < 23 → search right
Step 2: low=5, high=9, mid=7 → arr[7]=56 > 23 → search left
Step 3: low=5, high=6, mid=5 → arr[5]=23 == 23 → Found at index 5
```

---

## Code

### C

```c
#include <stdio.h>

int binarySearch(int arr[], int low, int high, int target) {
    if (low > high)
        return -1;

    int mid = low + (high - low) / 2;

    if (arr[mid] == target)
        return mid;
    else if (target < arr[mid])
        return binarySearch(arr, low, mid - 1, target);
    else
        return binarySearch(arr, mid + 1, high, target);
}

int main() {
    int arr[] = {2, 5, 8, 12, 16, 23, 38, 56, 72, 91};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 23;

    int result = binarySearch(arr, 0, n - 1, target);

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

int binarySearch(int arr[], int low, int high, int target) {
    if (low > high)
        return -1;

    int mid = low + (high - low) / 2;

    if (arr[mid] == target)
        return mid;
    else if (target < arr[mid])
        return binarySearch(arr, low, mid - 1, target);
    else
        return binarySearch(arr, mid + 1, high, target);
}

int main() {
    int arr[] = {2, 5, 8, 12, 16, 23, 38, 56, 72, 91};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 23;

    int result = binarySearch(arr, 0, n - 1, target);

    if (result != -1)
        cout << "Found at index " << result << endl;
    else
        cout << "Not found" << endl;

    return 0;
}
```

### Python

```python
def binary_search(arr, low, high, target):
    if low > high:
        return -1

    mid = (low + high) // 2

    if arr[mid] == target:
        return mid
    elif target < arr[mid]:
        return binary_search(arr, low, mid - 1, target)
    else:
        return binary_search(arr, mid + 1, high, target)

arr = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
target = 23

result = binary_search(arr, 0, len(arr) - 1, target)

if result != -1:
    print(f"Found at index {result}")
else:
    print("Not found")
```

---

## Sample Output

```
Found at index 5
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time (Best) | O(1) — target is at mid |
| Time (Worst) | O(log n) — halves search space each step |
| Space | O(log n) — recursion stack depth |

> **Note:** The iterative version (Problem 086) uses O(1) space. Use `low + (high - low) / 2` instead of `(low + high) / 2` to avoid integer overflow.
