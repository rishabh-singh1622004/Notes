# 158 - Check if Two Arrays are Equal

## Problem

Check whether two arrays contain the same elements with the same frequencies (order doesn't matter).

**Example:**
- Input: `arr1 = [1, 2, 5, 4, 0]`, `arr2 = [2, 4, 5, 0, 1]`
- Output: `Equal`

- Input: `arr1 = [1, 2, 5]`, `arr2 = [2, 4, 5]`
- Output: `Not Equal`

---

## Logic

1. If lengths differ → not equal.
2. Count frequency of each element in `arr1` using a hash map.
3. For each element in `arr2`, decrement its count in the hash map.
4. If any count goes below `0` or a key is missing → not equal.
5. If all counts are `0` → arrays are equal.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int areEqual(int arr1[], int n1, int arr2[], int n2) {
    if (n1 != n2)
        return 0;

    int freq[100001];
    memset(freq, 0, sizeof(freq));

    for (int i = 0; i < n1; i++)
        freq[arr1[i]]++;

    for (int i = 0; i < n2; i++) {
        freq[arr2[i]]--;
        if (freq[arr2[i]] < 0)
            return 0;
    }
    return 1;
}

int main() {
    int arr1[] = {1, 2, 5, 4, 0};
    int arr2[] = {2, 4, 5, 0, 1};
    int n1 = sizeof(arr1) / sizeof(arr1[0]);
    int n2 = sizeof(arr2) / sizeof(arr2[0]);

    if (areEqual(arr1, n1, arr2, n2))
        printf("Equal\n");
    else
        printf("Not Equal\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

bool areEqual(int arr1[], int n1, int arr2[], int n2) {
    if (n1 != n2)
        return false;

    unordered_map<int, int> freq;

    for (int i = 0; i < n1; i++)
        freq[arr1[i]]++;

    for (int i = 0; i < n2; i++) {
        freq[arr2[i]]--;
        if (freq[arr2[i]] < 0)
            return false;
    }
    return true;
}

int main() {
    int arr1[] = {1, 2, 5, 4, 0};
    int arr2[] = {2, 4, 5, 0, 1};
    int n1 = sizeof(arr1) / sizeof(arr1[0]);
    int n2 = sizeof(arr2) / sizeof(arr2[0]);

    if (areEqual(arr1, n1, arr2, n2))
        cout << "Equal" << endl;
    else
        cout << "Not Equal" << endl;

    return 0;
}
```

### Python

```python
from collections import Counter

def are_equal(arr1, arr2):
    return Counter(arr1) == Counter(arr2)

arr1 = [1, 2, 5, 4, 0]
arr2 = [2, 4, 5, 0, 1]

if are_equal(arr1, arr2):
    print("Equal")
else:
    print("Not Equal")
```

---

## Sample Output

```
Equal
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| Best Case | O(n) | O(n) |
| Worst Case | O(n) | O(n) |

> Frequency counting avoids sorting (O(n log n)) and gives an optimal O(n) solution.

---

[⬅ Back to Index](0-index.md)
