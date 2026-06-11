# 070 - Union of Two Arrays

## Problem

Find the union of two arrays (all unique elements from both arrays combined).

**Example:**
- Input: `[1, 2, 3, 4]` and `[3, 4, 5, 6]`
- Output: `[1, 2, 3, 4, 5, 6]`

---

## Logic

1. Use a set to store all elements from both arrays.
2. Sets automatically handle duplicates.
3. The set contents are the union.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int arr1[] = {1, 2, 3, 4};
    int arr2[] = {3, 4, 5, 6};
    int n1 = 4, n2 = 4;

    int result[8];
    int k = 0;

    // Add all from arr1
    for (int i = 0; i < n1; i++)
        result[k++] = arr1[i];

    // Add from arr2 only if not already in result
    for (int i = 0; i < n2; i++) {
        int found = 0;
        for (int j = 0; j < k; j++) {
            if (arr2[i] == result[j]) {
                found = 1;
                break;
            }
        }
        if (!found)
            result[k++] = arr2[i];
    }

    printf("Union: ");
    for (int i = 0; i < k; i++)
        printf("%d ", result[i]);
    printf("\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {
    int arr1[] = {1, 2, 3, 4};
    int arr2[] = {3, 4, 5, 6};
    int n1 = 4, n2 = 4;

    set<int> s;
    for (int i = 0; i < n1; i++) s.insert(arr1[i]);
    for (int i = 0; i < n2; i++) s.insert(arr2[i]);

    cout << "Union: ";
    for (int val : s)
        cout << val << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
arr1 = [1, 2, 3, 4]
arr2 = [3, 4, 5, 6]

union = list(set(arr1) | set(arr2))
print("Union:", sorted(union))
```

---

## Sample Output

```
Union: 1 2 3 4 5 6
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| C (Brute Force) | O(n1 × n2) | O(n1 + n2) |
| C++ / Python (Set) | O(n1 + n2) | O(n1 + n2) |

---

[⬅ Back to Index](README.md)
