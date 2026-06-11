# 073 - Leaders in an Array

## Problem

An element is a **leader** if it is greater than all elements to its right. The rightmost element is always a leader.

**Example:**
- Input: `[16, 17, 4, 3, 5, 2]`
- Output: `17 5 2`

---

## Logic

1. Start from the **rightmost** element — it is always a leader.
2. Traverse from right to left.
3. Keep track of the maximum element seen so far from the right.
4. If current element > max so far → it is a leader.

---

## Code

### C

```c
#include <stdio.h>

void findLeaders(int arr[], int n) {
    int maxFromRight = arr[n - 1];
    printf("Leaders: %d ", maxFromRight);

    for (int i = n - 2; i >= 0; i--) {
        if (arr[i] > maxFromRight) {
            maxFromRight = arr[i];
            printf("%d ", maxFromRight);
        }
    }
    printf("\n");
}

int main() {
    int arr[] = {16, 17, 4, 3, 5, 2};
    int n = sizeof(arr) / sizeof(arr[0]);

    findLeaders(arr, n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <vector>
using namespace std;

vector<int> findLeaders(int arr[], int n) {
    vector<int> leaders;
    int maxFromRight = arr[n - 1];
    leaders.push_back(maxFromRight);

    for (int i = n - 2; i >= 0; i--) {
        if (arr[i] > maxFromRight) {
            maxFromRight = arr[i];
            leaders.push_back(maxFromRight);
        }
    }
    return leaders;
}

int main() {
    int arr[] = {16, 17, 4, 3, 5, 2};
    int n = sizeof(arr) / sizeof(arr[0]);

    vector<int> leaders = findLeaders(arr, n);

    cout << "Leaders: ";
    for (int i = leaders.size() - 1; i >= 0; i--)
        cout << leaders[i] << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
def find_leaders(arr):
    leaders = []
    max_from_right = arr[-1]
    leaders.append(max_from_right)

    for i in range(len(arr) - 2, -1, -1):
        if arr[i] > max_from_right:
            max_from_right = arr[i]
            leaders.append(max_from_right)

    return leaders[::-1]  # reverse to get left-to-right order

arr = [16, 17, 4, 3, 5, 2]
print("Leaders:", find_leaders(arr))
```

---

## Sample Output

```
Leaders: 17 5 2
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) — excluding output storage |

---

[⬅ Back to Index](README.md)
