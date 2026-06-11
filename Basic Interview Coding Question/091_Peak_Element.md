# 091 – Find Peak Element

## Problem
A **peak element** is an element that is **greater than its neighbors**.  
Given an array, find any one peak element and return its index.

- First element is peak if `arr[0] > arr[1]`.
- Last element is peak if `arr[n-1] > arr[n-2]`.
- Middle element is peak if `arr[i] > arr[i-1]` and `arr[i] > arr[i+1]`.

**Example:**
```
Array: [1, 3, 20, 4, 1, 0]
Output: Peak = 20 at index 2
```

---

## Logic (Binary Search Approach)

1. Find `mid`.
2. If `arr[mid]` is greater than both neighbors → it's a peak.
3. If `arr[mid-1] > arr[mid]` → peak lies on the **left side**.
4. If `arr[mid+1] > arr[mid]` → peak lies on the **right side**.

> The idea: move towards the **higher neighbor** — a peak is guaranteed to exist on that side.

```
Array: [1, 3, 20, 4, 1, 0]

Step 1: low=0, high=5, mid=2 → arr[2]=20
        20 > arr[1]=3 and 20 > arr[3]=4 → Peak found at index 2!
```

---

## Code

### C
```c
#include <stdio.h>

int findPeak(int arr[], int n) {
    int low = 0, high = n - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        int left = (mid > 0) ? arr[mid - 1] : -1;
        int right = (mid < n - 1) ? arr[mid + 1] : -1;

        if (arr[mid] >= left && arr[mid] >= right)
            return mid;
        else if (mid > 0 && arr[mid - 1] > arr[mid])
            high = mid - 1;
        else
            low = mid + 1;
    }
    return -1;
}

int main() {
    int arr[] = {1, 3, 20, 4, 1, 0};
    int n = sizeof(arr) / sizeof(arr[0]);

    int idx = findPeak(arr, n);
    printf("Peak = %d at index %d\n", arr[idx], idx);

    return 0;
}
```

### C++
```cpp
#include <iostream>
using namespace std;

int findPeak(int arr[], int n) {
    int low = 0, high = n - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        int left = (mid > 0) ? arr[mid - 1] : -1;
        int right = (mid < n - 1) ? arr[mid + 1] : -1;

        if (arr[mid] >= left && arr[mid] >= right)
            return mid;
        else if (mid > 0 && arr[mid - 1] > arr[mid])
            high = mid - 1;
        else
            low = mid + 1;
    }
    return -1;
}

int main() {
    int arr[] = {1, 3, 20, 4, 1, 0};
    int n = sizeof(arr) / sizeof(arr[0]);

    int idx = findPeak(arr, n);
    cout << "Peak = " << arr[idx] << " at index " << idx << endl;

    return 0;
}
```

### Python
```python
def find_peak(arr):
    low, high = 0, len(arr) - 1

    while low <= high:
        mid = (low + high) // 2

        left = arr[mid - 1] if mid > 0 else -1
        right = arr[mid + 1] if mid < len(arr) - 1 else -1

        if arr[mid] >= left and arr[mid] >= right:
            return mid
        elif mid > 0 and arr[mid - 1] > arr[mid]:
            high = mid - 1
        else:
            low = mid + 1

    return -1

arr = [1, 3, 20, 4, 1, 0]

idx = find_peak(arr)
print(f"Peak = {arr[idx]} at index {idx}")
```

---

## Sample Output
```
Peak = 20 at index 2
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(log n) |
| Space | O(1) |

---

## Important Notes

| Point | Detail |
|-------|--------|
| Multiple peaks? | Any one valid peak can be returned |
| Works on unsorted? | Yes — no sorting needed |
| Why binary search works? | Moving towards higher neighbor guarantees a peak exists on that side |

---

[⬅ Back to Index](0-index.md)
