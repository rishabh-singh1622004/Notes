# 063 - Merge Two Arrays

## Problem

Merge two arrays into a single array.

**Example:**
- Input: `[1, 3, 5]` and `[2, 4, 6]`
- Output: `[1, 3, 5, 2, 4, 6]`

---

## Logic

1. Create a new array of size `n1 + n2`.
2. Copy all elements of the first array.
3. Then copy all elements of the second array.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int arr1[] = {1, 3, 5};
    int arr2[] = {2, 4, 6};
    int n1 = 3, n2 = 3;

    int merged[6];

    for (int i = 0; i < n1; i++)
        merged[i] = arr1[i];

    for (int i = 0; i < n2; i++)
        merged[n1 + i] = arr2[i];

    printf("Merged array: ");
    for (int i = 0; i < n1 + n2; i++)
        printf("%d ", merged[i]);
    printf("\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> arr1 = {1, 3, 5};
    vector<int> arr2 = {2, 4, 6};

    vector<int> merged;
    merged.insert(merged.end(), arr1.begin(), arr1.end());
    merged.insert(merged.end(), arr2.begin(), arr2.end());

    cout << "Merged array: ";
    for (int val : merged)
        cout << val << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
arr1 = [1, 3, 5]
arr2 = [2, 4, 6]

merged = arr1 + arr2
print("Merged array:", merged)
```

---

## Sample Output

```
Merged array: 1 3 5 2 4 6
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n1 + n2) | O(n1 + n2) |

---

[⬅ Back to Index](README.md)
