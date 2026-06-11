# 061 - Search an Element in an Array (Linear Search)

## Problem

Search for a given element in an array and return its index.

**Example:**
- Input: Array = `[10, 20, 30, 40, 50]`, Key = `30`
- Output: `Found at index 2`

---

## Logic

1. Loop through the array from start to end.
2. Compare each element with the key.
3. If found → return the index.
4. If loop ends without finding → element not present.

---

## Code

### C

```c
#include <stdio.h>

int linearSearch(int arr[], int n, int key) {
    for (int i = 0; i < n; i++) {
        if (arr[i] == key)
            return i;
    }
    return -1;
}

int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int n = sizeof(arr) / sizeof(arr[0]);
    int key = 30;

    int result = linearSearch(arr, n, key);

    if (result != -1)
        printf("%d found at index %d\n", key, result);
    else
        printf("%d not found\n", key);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int linearSearch(int arr[], int n, int key) {
    for (int i = 0; i < n; i++) {
        if (arr[i] == key)
            return i;
    }
    return -1;
}

int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int n = sizeof(arr) / sizeof(arr[0]);
    int key = 30;

    int result = linearSearch(arr, n, key);

    if (result != -1)
        cout << key << " found at index " << result << endl;
    else
        cout << key << " not found" << endl;

    return 0;
}
```

### Python

```python
arr = [10, 20, 30, 40, 50]
key = 30

if key in arr:
    print(f"{key} found at index {arr.index(key)}")
else:
    print(f"{key} not found")
```

---

## Sample Output

```
30 found at index 2
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| Best Case | O(1) | O(1) |
| Worst Case | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
