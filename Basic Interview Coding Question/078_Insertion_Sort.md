# 078 - Insertion Sort

## Problem

Sort an array in ascending order using Insertion Sort.

**Example:**
- Input: `[12, 11, 13, 5, 6]`
- Output: `[5, 6, 11, 12, 13]`

---

## Logic

1. Start from the second element (index 1).
2. Pick the current element as `key`.
3. Compare `key` with elements on its left.
4. Shift all larger elements one position to the right.
5. Insert `key` at the correct position.
6. Repeat for all elements.

### How it works (visual):

```
[12, 11, 13, 5, 6]    key = 11
 11 < 12 → shift 12 → insert 11
[11, 12, 13, 5, 6]    key = 13
 13 > 12 → no shift
[11, 12, 13, 5, 6]    key = 5
 5 < 13 → shift, 5 < 12 → shift, 5 < 11 → shift → insert 5
[5, 11, 12, 13, 6]    key = 6
 6 < 13 → shift, 6 < 12 → shift, 6 < 11 → shift → insert 6
[5, 6, 11, 12, 13]    → Sorted!
```

---

## Code

### C

```c
#include <stdio.h>

void insertionSort(int arr[], int n) {
    for (int i = 1; i < n; i++) {
        int key = arr[i];
        int j = i - 1;

        // Shift elements greater than key to the right
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}

int main() {
    int arr[] = {12, 11, 13, 5, 6};
    int n = sizeof(arr) / sizeof(arr[0]);

    insertionSort(arr, n);

    printf("Sorted array: ");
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

void insertionSort(int arr[], int n) {
    for (int i = 1; i < n; i++) {
        int key = arr[i];
        int j = i - 1;

        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}

int main() {
    int arr[] = {12, 11, 13, 5, 6};
    int n = sizeof(arr) / sizeof(arr[0]);

    insertionSort(arr, n);

    cout << "Sorted array: ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1

        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key

    return arr

arr = [12, 11, 13, 5, 6]
print("Sorted array:", insertion_sort(arr))
```

---

## Sample Output

```
Sorted array: 5 6 11 12 13
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| Best (already sorted) | O(n) | O(1) |
| Average | O(n²) | O(1) |
| Worst (reverse sorted) | O(n²) | O(1) |

**Stable:** Yes  
**Adaptive:** Yes — runs faster on nearly sorted arrays.

---

## When to Use

- Small arrays
- Nearly sorted data (very efficient)
- Online sorting (can sort as data arrives)
- Used internally by many hybrid algorithms (like TimSort)

---

[⬅ Back to Index](README.md)
