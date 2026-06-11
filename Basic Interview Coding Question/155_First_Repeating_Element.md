# 155 - Find First Repeating Element

## Problem

Find the first element in an array that appears more than once.

**Example:**
- Input: `[10, 5, 3, 4, 3, 5, 6]`
- Output: `5` (5 is the first element that repeats later)

---

## Logic

1. Traverse the array from **right to left**.
2. Use a hash set to track visited elements.
3. If the current element is already in the set → update the result.
4. If not → add it to the set.
5. Since we go right to left, the last updated result is the **first** repeating element from the left.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int firstRepeating(int arr[], int n) {
    int hash[100001];
    memset(hash, 0, sizeof(hash));
    int result = -1;

    for (int i = n - 1; i >= 0; i--) {
        if (hash[arr[i]])
            result = i;
        else
            hash[arr[i]] = 1;
    }
    return result;
}

int main() {
    int arr[] = {10, 5, 3, 4, 3, 5, 6};
    int n = sizeof(arr) / sizeof(arr[0]);

    int idx = firstRepeating(arr, n);

    if (idx != -1)
        printf("First repeating element: %d\n", arr[idx]);
    else
        printf("No repeating element found\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int firstRepeating(int arr[], int n) {
    unordered_set<int> visited;
    int result = -1;

    for (int i = n - 1; i >= 0; i--) {
        if (visited.count(arr[i]))
            result = i;
        else
            visited.insert(arr[i]);
    }
    return result;
}

int main() {
    int arr[] = {10, 5, 3, 4, 3, 5, 6};
    int n = sizeof(arr) / sizeof(arr[0]);

    int idx = firstRepeating(arr, n);

    if (idx != -1)
        cout << "First repeating element: " << arr[idx] << endl;
    else
        cout << "No repeating element found" << endl;

    return 0;
}
```

### Python

```python
def first_repeating(arr):
    visited = set()
    result = -1

    for i in range(len(arr) - 1, -1, -1):
        if arr[i] in visited:
            result = i
        else:
            visited.add(arr[i])

    return result

arr = [10, 5, 3, 4, 3, 5, 6]

idx = first_repeating(arr)
if idx != -1:
    print(f"First repeating element: {arr[idx]}")
else:
    print("No repeating element found")
```

---

## Sample Output

```
First repeating element: 5
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| Best Case | O(n) | O(n) |
| Worst Case | O(n) | O(n) |

> Uses a single pass (right to left) with a hash set, making it optimal.

---

[⬅ Back to Index](0-index.md)
