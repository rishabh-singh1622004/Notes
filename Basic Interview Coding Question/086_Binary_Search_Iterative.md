# 086 – Binary Search (Iterative)

## Problem
Search for a target element in a **sorted array** by repeatedly dividing the search range in half.

**Example:**
```
Array: [2, 5, 8, 12, 16, 23, 38, 45]
Target: 23
Output: Found at index 5
```

---

## Logic

1. Set `low = 0` and `high = n - 1`.
2. Find `mid = (low + high) / 2`.
3. If `arr[mid] == target` → found.
4. If `target < arr[mid]` → search left half (`high = mid - 1`).
5. If `target > arr[mid]` → search right half (`low = mid + 1`).
6. Repeat until `low > high`.

```
Array: [2, 5, 8, 12, 16, 23, 38, 45]   Target: 23

Step 1: low=0, high=7, mid=3 → arr[3]=12 < 23 → go right
Step 2: low=4, high=7, mid=5 → arr[5]=23 == 23 → Found!
```

> **Prerequisite:** Array must be **sorted**.

---

## Code

### C
```c
#include <stdio.h>

int binarySearch(int arr[], int n, int target) {
    int low = 0, high = n - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (arr[mid] == target)
            return mid;
        else if (arr[mid] < target)
            low = mid + 1;
        else
            high = mid - 1;
    }
    return -1;
}

int main() {
    int arr[] = {2, 5, 8, 12, 16, 23, 38, 45};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 23;

    int result = binarySearch(arr, n, target);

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

int binarySearch(int arr[], int n, int target) {
    int low = 0, high = n - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (arr[mid] == target)
            return mid;
        else if (arr[mid] < target)
            low = mid + 1;
        else
            high = mid - 1;
    }
    return -1;
}

int main() {
    int arr[] = {2, 5, 8, 12, 16, 23, 38, 45};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 23;

    int result = binarySearch(arr, n, target);

    if (result != -1)
        cout << "Found at index " << result << endl;
    else
        cout << "Not found" << endl;

    return 0;
}
```

### Python
```python
def binary_search(arr, target):
    low, high = 0, len(arr) - 1

    while low <= high:
        mid = (low + high) // 2

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1

    return -1

arr = [2, 5, 8, 12, 16, 23, 38, 45]
target = 23

result = binary_search(arr, target)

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
| Time (Best) | O(1) — found at mid |
| Time (Worst) | O(log n) |
| Time (Average) | O(log n) |
| Space | O(1) |

---

## Key Point: Why `low + (high - low) / 2`?

Using `(low + high) / 2` can cause **integer overflow** when `low` and `high` are large.  
`low + (high - low) / 2` avoids this issue and gives the same result.

---

## Linear Search vs Binary Search

| Feature | Linear Search | Binary Search |
|---------|--------------|---------------|
| Array requirement | Any | Sorted only |
| Time complexity | O(n) | O(log n) |
| Approach | Sequential | Divide & conquer |
| Best for | Small/unsorted data | Large sorted data |

---

[⬅ Back to Index](0-index.md)
