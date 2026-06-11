# 065 - Rotate Array (Left and Right)

## Problem

Rotate an array by `k` positions to the left or right.

**Example (Left Rotate by 2):**
- Input: `[1, 2, 3, 4, 5]`
- Output: `[3, 4, 5, 1, 2]`

**Example (Right Rotate by 2):**
- Input: `[1, 2, 3, 4, 5]`
- Output: `[4, 5, 1, 2, 3]`

---

## Logic (Reversal Algorithm — Efficient)

### Left Rotate by k:
1. Reverse first `k` elements.
2. Reverse remaining `n-k` elements.
3. Reverse the entire array.

### Right Rotate by k:
1. Reverse entire array.
2. Reverse first `k` elements.
3. Reverse remaining `n-k` elements.

---

## Code

### C

```c
#include <stdio.h>

void reverse(int arr[], int start, int end) {
    while (start < end) {
        int temp = arr[start];
        arr[start] = arr[end];
        arr[end] = temp;
        start++;
        end--;
    }
}

void leftRotate(int arr[], int n, int k) {
    k = k % n;
    reverse(arr, 0, k - 1);
    reverse(arr, k, n - 1);
    reverse(arr, 0, n - 1);
}

void printArray(int arr[], int n) {
    for (int i = 0; i < n; i++)
        printf("%d ", arr[i]);
    printf("\n");
}

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int n = 5, k = 2;

    printf("Original: ");
    printArray(arr, n);

    leftRotate(arr, n, k);

    printf("Left rotated by %d: ", k);
    printArray(arr, n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

void leftRotate(int arr[], int n, int k) {
    k = k % n;
    reverse(arr, arr + k);
    reverse(arr + k, arr + n);
    reverse(arr, arr + n);
}

void rightRotate(int arr[], int n, int k) {
    k = k % n;
    reverse(arr, arr + n);
    reverse(arr, arr + k);
    reverse(arr + k, arr + n);
}

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int n = 5, k = 2;

    leftRotate(arr, n, k);

    cout << "Left rotated by " << k << ": ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
arr = [1, 2, 3, 4, 5]
k = 2

# Left Rotate
left_rotated = arr[k:] + arr[:k]
print("Left rotated by", k, ":", left_rotated)

# Right Rotate
right_rotated = arr[-k:] + arr[:-k]
print("Right rotated by", k, ":", right_rotated)
```

---

## Sample Output

```
Left rotated by 2: [3, 4, 5, 1, 2]
Right rotated by 2: [4, 5, 1, 2, 3]
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| Reversal Algorithm | O(n) | O(1) |
| Python Slicing | O(n) | O(n) |

---

[⬅ Back to Index](README.md)
