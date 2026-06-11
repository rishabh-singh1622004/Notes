# 090 – Search in Rotated Sorted Array

## Problem
Given a **sorted array that has been rotated** at some pivot, search for a target element in O(log n) time.

**Example:**
```
Original Sorted: [1, 2, 3, 4, 5, 6, 7]
Rotated at pivot: [4, 5, 6, 7, 1, 2, 3]
Target: 6
Output: Found at index 2
```

---

## Logic

Use **modified Binary Search**:

1. Find `mid`. At least one half (left or right) is always sorted.
2. Check which half is sorted:
   - If **left half is sorted** (`arr[low] <= arr[mid]`):
     - If target lies in left half → search left.
     - Else → search right.
   - If **right half is sorted**:
     - If target lies in right half → search right.
     - Else → search left.

```
Array: [4, 5, 6, 7, 1, 2, 3]   Target: 6

Step 1: low=0, high=6, mid=3 → arr[3]=7
        Left [4,5,6,7] is sorted. Target 6 is in [4,7] → go left
Step 2: low=0, high=2, mid=1 → arr[1]=5
        Left [4,5] is sorted. Target 6 > 5 → go right
Step 3: low=2, high=2, mid=2 → arr[2]=6 → Found!
```

---

## Code

### C
```c
#include <stdio.h>

int searchRotated(int arr[], int n, int target) {
    int low = 0, high = n - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (arr[mid] == target)
            return mid;

        // Left half is sorted
        if (arr[low] <= arr[mid]) {
            if (target >= arr[low] && target < arr[mid])
                high = mid - 1;
            else
                low = mid + 1;
        }
        // Right half is sorted
        else {
            if (target > arr[mid] && target <= arr[high])
                low = mid + 1;
            else
                high = mid - 1;
        }
    }
    return -1;
}

int main() {
    int arr[] = {4, 5, 6, 7, 1, 2, 3};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 6;

    int result = searchRotated(arr, n, target);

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

int searchRotated(int arr[], int n, int target) {
    int low = 0, high = n - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (arr[mid] == target)
            return mid;

        // Left half is sorted
        if (arr[low] <= arr[mid]) {
            if (target >= arr[low] && target < arr[mid])
                high = mid - 1;
            else
                low = mid + 1;
        }
        // Right half is sorted
        else {
            if (target > arr[mid] && target <= arr[high])
                low = mid + 1;
            else
                high = mid - 1;
        }
    }
    return -1;
}

int main() {
    int arr[] = {4, 5, 6, 7, 1, 2, 3};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 6;

    int result = searchRotated(arr, n, target);

    if (result != -1)
        cout << "Found at index " << result << endl;
    else
        cout << "Not found" << endl;

    return 0;
}
```

### Python
```python
def search_rotated(arr, target):
    low, high = 0, len(arr) - 1

    while low <= high:
        mid = (low + high) // 2

        if arr[mid] == target:
            return mid

        # Left half is sorted
        if arr[low] <= arr[mid]:
            if arr[low] <= target < arr[mid]:
                high = mid - 1
            else:
                low = mid + 1
        # Right half is sorted
        else:
            if arr[mid] < target <= arr[high]:
                low = mid + 1
            else:
                high = mid - 1

    return -1

arr = [4, 5, 6, 7, 1, 2, 3]
target = 6

result = search_rotated(arr, target)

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
| Time | O(log n) |
| Space | O(1) |

---

## Key Insight

> In a rotated sorted array, **at least one half is always sorted**. Use this property to decide which half to search.

---

[⬅ Back to Index](0-index.md)
