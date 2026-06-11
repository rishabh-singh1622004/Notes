# 089 – Count Occurrences in Sorted Array

## Problem
Given a sorted array, count how many times a target element appears.

**Example:**
```
Array: [1, 2, 3, 3, 3, 3, 5, 6]
Target: 3
Output: Count = 4
```

---

## Logic

Use the **First and Last Occurrence** approach (from Problem 088):

1. Find the **first occurrence** index using binary search.
2. Find the **last occurrence** index using binary search.
3. If found: `count = last - first + 1`.
4. If not found: `count = 0`.

```
Array: [1, 2, 3, 3, 3, 3, 5, 6]   Target: 3
First = 2, Last = 5
Count = 5 - 2 + 1 = 4
```

> **Why not linear scan?** Linear scan is O(n). Using binary search is O(log n).

---

## Code

### C
```c
#include <stdio.h>

int findFirst(int arr[], int n, int target) {
    int low = 0, high = n - 1, first = -1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (arr[mid] == target) {
            first = mid;
            high = mid - 1;
        } else if (arr[mid] < target)
            low = mid + 1;
        else
            high = mid - 1;
    }
    return first;
}

int findLast(int arr[], int n, int target) {
    int low = 0, high = n - 1, last = -1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (arr[mid] == target) {
            last = mid;
            low = mid + 1;
        } else if (arr[mid] < target)
            low = mid + 1;
        else
            high = mid - 1;
    }
    return last;
}

int main() {
    int arr[] = {1, 2, 3, 3, 3, 3, 5, 6};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 3;

    int first = findFirst(arr, n, target);
    int last = findLast(arr, n, target);

    if (first == -1)
        printf("Element not found. Count = 0\n");
    else
        printf("Count = %d\n", last - first + 1);

    return 0;
}
```

### C++
```cpp
#include <iostream>
using namespace std;

int findFirst(int arr[], int n, int target) {
    int low = 0, high = n - 1, first = -1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (arr[mid] == target) {
            first = mid;
            high = mid - 1;
        } else if (arr[mid] < target)
            low = mid + 1;
        else
            high = mid - 1;
    }
    return first;
}

int findLast(int arr[], int n, int target) {
    int low = 0, high = n - 1, last = -1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (arr[mid] == target) {
            last = mid;
            low = mid + 1;
        } else if (arr[mid] < target)
            low = mid + 1;
        else
            high = mid - 1;
    }
    return last;
}

int main() {
    int arr[] = {1, 2, 3, 3, 3, 3, 5, 6};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 3;

    int first = findFirst(arr, n, target);
    int last = findLast(arr, n, target);

    if (first == -1)
        cout << "Element not found. Count = 0" << endl;
    else
        cout << "Count = " << last - first + 1 << endl;

    return 0;
}
```

### Python
```python
def find_first(arr, target):
    low, high, first = 0, len(arr) - 1, -1
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:
            first = mid
            high = mid - 1
        elif arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return first

def find_last(arr, target):
    low, high, last = 0, len(arr) - 1, -1
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:
            last = mid
            low = mid + 1
        elif arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return last

arr = [1, 2, 3, 3, 3, 3, 5, 6]
target = 3

first = find_first(arr, target)
last = find_last(arr, target)

if first == -1:
    print("Element not found. Count = 0")
else:
    print(f"Count = {last - first + 1}")
```

---

## Sample Output
```
Count = 4
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(log n) |
| Space | O(1) |

> Much better than O(n) linear counting!

---

[⬅ Back to Index](0-index.md)
