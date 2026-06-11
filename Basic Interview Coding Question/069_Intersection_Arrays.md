# 069 - Intersection of Two Arrays

## Problem

Find common elements present in both arrays.

**Example:**
- Input: `[1, 2, 3, 4, 5]` and `[3, 4, 5, 6, 7]`
- Output: `[3, 4, 5]`

---

## Logic

1. Use a hash set to store elements of the first array.
2. Traverse the second array — if an element is found in the set → it is common.
3. Add it to the result (and remove from set to avoid duplicates).

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int arr1[] = {1, 2, 3, 4, 5};
    int arr2[] = {3, 4, 5, 6, 7};
    int n1 = 5, n2 = 5;

    printf("Intersection: ");
    for (int i = 0; i < n1; i++) {
        for (int j = 0; j < n2; j++) {
            if (arr1[i] == arr2[j]) {
                printf("%d ", arr1[i]);
                break;
            }
        }
    }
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
    int arr1[] = {1, 2, 3, 4, 5};
    int arr2[] = {3, 4, 5, 6, 7};
    int n1 = 5, n2 = 5;

    set<int> s(arr1, arr1 + n1);

    cout << "Intersection: ";
    for (int i = 0; i < n2; i++) {
        if (s.count(arr2[i])) {
            cout << arr2[i] << " ";
            s.erase(arr2[i]); // avoid printing duplicates
        }
    }
    cout << endl;

    return 0;
}
```

### Python

```python
arr1 = [1, 2, 3, 4, 5]
arr2 = [3, 4, 5, 6, 7]

intersection = list(set(arr1) & set(arr2))
print("Intersection:", sorted(intersection))
```

---

## Sample Output

```
Intersection: 3 4 5
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| C (Brute Force) | O(n1 × n2) | O(1) |
| C++ / Python (Hash Set) | O(n1 + n2) | O(n1) |

---

[⬅ Back to Index](README.md)
