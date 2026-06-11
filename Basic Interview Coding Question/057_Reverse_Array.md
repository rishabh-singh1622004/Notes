# 057 - Reverse an Array

## Problem

Reverse the elements of an array.

**Example:**
- Input: `[1, 2, 3, 4, 5]`
- Output: `[5, 4, 3, 2, 1]`

---

## Logic (Two Pointer)

1. Place one pointer at the start (`left = 0`) and one at the end (`right = n-1`).
2. Swap `arr[left]` and `arr[right]`.
3. Move `left` forward and `right` backward.
4. Repeat until `left >= right`.

---

## Code

### C

```c
#include <stdio.h>

void reverseArray(int arr[], int n) {
    int left = 0, right = n - 1;
    while (left < right) {
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        left++;
        right--;
    }
}

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int n = sizeof(arr) / sizeof(arr[0]);

    reverseArray(arr, n);

    printf("Reversed array: ");
    for (int i = 0; i < n; i++)
        printf("%d ", arr[i]);
    printf("\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int n = sizeof(arr) / sizeof(arr[0]);

    int left = 0, right = n - 1;
    while (left < right) {
        swap(arr[left], arr[right]);
        left++;
        right--;
    }

    cout << "Reversed array: ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
arr = [1, 2, 3, 4, 5]

arr.reverse()
# Or: arr = arr[::-1]

print("Reversed array:", arr)
```

---

## Sample Output

```
Reversed array: 5 4 3 2 1
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
