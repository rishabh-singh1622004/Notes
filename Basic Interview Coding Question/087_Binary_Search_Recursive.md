# 087 – Binary Search (Recursive)

## Problem
Search for a target element in a **sorted array** using recursion (divide and conquer).

**Example:**
```
Array: [3, 7, 11, 15, 19, 25, 30]
Target: 15
Output: Found at index 3
```

---

## Logic

1. Base case: If `low > high` → element not found, return -1.
2. Find `mid = (low + high) / 2`.
3. If `arr[mid] == target` → return mid.
4. If `target < arr[mid]` → recursively search left half.
5. If `target > arr[mid]` → recursively search right half.

```
binarySearch(arr, 0, 6, 15)
  → mid=3, arr[3]=15 == 15 → Found! Return 3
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
    else if (arr[mid] < target)
        return binarySearch(arr, mid + 1, high, target);
    else
        return binarySearch(arr, low, mid - 1, target);
}

int main() {
    int arr[] = {3, 7, 11, 15, 19, 25, 30};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 15;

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
    else if (arr[mid] < target)
        return binarySearch(arr, mid + 1, high, target);
    else
        return binarySearch(arr, low, mid - 1, target);
}

int main() {
    int arr[] = {3, 7, 11, 15, 19, 25, 30};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 15;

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
    elif arr[mid] < target:
        return binary_search(arr, mid + 1, high, target)
    else:
        return binary_search(arr, low, mid - 1, target)

arr = [3, 7, 11, 15, 19, 25, 30]
target = 15

result = binary_search(arr, 0, len(arr) - 1, target)

if result != -1:
    print(f"Found at index {result}")
else:
    print("Not found")
```

---

## Sample Output
```
Found at index 3
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time (Best) | O(1) |
| Time (Worst) | O(log n) |
| Time (Average) | O(log n) |
| Space | O(log n) — due to recursion stack |

---

## Iterative vs Recursive Binary Search

| Feature | Iterative | Recursive |
|---------|-----------|-----------|
| Time | O(log n) | O(log n) |
| Space | O(1) | O(log n) — recursion stack |
| Readability | Loop-based | Cleaner, elegant |
| Stack overflow risk | No | Yes, for very large arrays |
| Preferred in interviews | Both accepted | Good for recursion practice |

---

[⬅ Back to Index](0-index.md)
