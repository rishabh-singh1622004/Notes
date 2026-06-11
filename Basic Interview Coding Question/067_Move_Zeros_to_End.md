# 067 - Move All Zeros to End

## Problem

Move all zeros in an array to the end while keeping the order of non-zero elements.

**Example:**
- Input: `[0, 1, 0, 3, 12]`
- Output: `[1, 3, 12, 0, 0]`

---

## Logic

1. Use a pointer `j = 0` to track the position for non-zero elements.
2. Traverse the array — whenever a non-zero element is found, place it at index `j` and increment `j`.
3. After traversal, fill the remaining positions with zeros.

---

## Code

### C

```c
#include <stdio.h>

void moveZeros(int arr[], int n) {
    int j = 0;

    // Move non-zero elements to the front
    for (int i = 0; i < n; i++) {
        if (arr[i] != 0) {
            arr[j++] = arr[i];
        }
    }

    // Fill remaining with zeros
    while (j < n) {
        arr[j++] = 0;
    }
}

int main() {
    int arr[] = {0, 1, 0, 3, 12};
    int n = 5;

    moveZeros(arr, n);

    printf("Result: ");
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

void moveZeros(int arr[], int n) {
    int j = 0;

    for (int i = 0; i < n; i++) {
        if (arr[i] != 0) {
            swap(arr[i], arr[j]);
            j++;
        }
    }
}

int main() {
    int arr[] = {0, 1, 0, 3, 12};
    int n = 5;

    moveZeros(arr, n);

    cout << "Result: ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
arr = [0, 1, 0, 3, 12]

j = 0
for i in range(len(arr)):
    if arr[i] != 0:
        arr[i], arr[j] = arr[j], arr[i]
        j += 1

print("Result:", arr)
```

---

## Sample Output

```
Result: 1 3 12 0 0
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
