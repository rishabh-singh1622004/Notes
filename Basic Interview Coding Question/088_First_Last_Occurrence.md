# 088 – Find First and Last Occurrence in Sorted Array

## Problem
Given a sorted array and a target, find the **first** and **last** position (index) of the target.  
If target is not found, return `-1` for both.

**Example:**
```
Array: [1, 3, 5, 5, 5, 5, 8, 9]
Target: 5
Output: First = 2, Last = 5
```

---

## Logic

Use **modified Binary Search** twice:
1. **Find First Occurrence:** When `arr[mid] == target`, don't stop — move left (`high = mid - 1`) to find earlier occurrence. Store `mid` as answer.
2. **Find Last Occurrence:** When `arr[mid] == target`, move right (`low = mid + 1`) to find later occurrence. Store `mid` as answer.

```
Array: [1, 3, 5, 5, 5, 5, 8, 9]   Target: 5

Finding First:
  mid=3 → arr[3]=5 → ans=3, go left → mid=1 → arr[1]=3 → go right → mid=2 → arr[2]=5 → ans=2, go left → stop
  First = 2

Finding Last:
  mid=3 → arr[3]=5 → ans=3, go right → mid=5 → arr[5]=5 → ans=5, go right → mid=6 → arr[6]=8 → go left → stop
  Last = 5
```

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
            high = mid - 1;  // keep searching left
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
            low = mid + 1;  // keep searching right
        } else if (arr[mid] < target)
            low = mid + 1;
        else
            high = mid - 1;
    }
    return last;
}

int main() {
    int arr[] = {1, 3, 5, 5, 5, 5, 8, 9};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 5;

    printf("First Occurrence: %d\n", findFirst(arr, n, target));
    printf("Last Occurrence: %d\n", findLast(arr, n, target));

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
    int arr[] = {1, 3, 5, 5, 5, 5, 8, 9};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 5;

    cout << "First Occurrence: " << findFirst(arr, n, target) << endl;
    cout << "Last Occurrence: " << findLast(arr, n, target) << endl;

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
            high = mid - 1  # search left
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
            low = mid + 1  # search right
        elif arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return last

arr = [1, 3, 5, 5, 5, 5, 8, 9]
target = 5

print(f"First Occurrence: {find_first(arr, target)}")
print(f"Last Occurrence: {find_last(arr, target)}")
```

---

## Sample Output
```
First Occurrence: 2
Last Occurrence: 5
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(log n) — two binary searches |
| Space | O(1) |

---

[⬅ Back to Index](0-index.md)
