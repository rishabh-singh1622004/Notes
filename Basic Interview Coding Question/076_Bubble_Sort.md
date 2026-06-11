# 076 - Bubble Sort

## Problem

Sort an array in ascending order using Bubble Sort.

**Example:**
- Input: `[64, 34, 25, 12, 22, 11, 90]`
- Output: `[11, 12, 22, 25, 34, 64, 90]`

---

## Logic

1. Compare each pair of adjacent elements.
2. If the left element is greater than the right → **swap** them.
3. After each full pass, the largest unsorted element "bubbles up" to its correct position.
4. Repeat for `n-1` passes.

### How it works (visual):

```
Pass 1: [64, 34, 25, 12, 22, 11, 90]
         64 > 34 → swap → [34, 64, 25, 12, 22, 11, 90]
         64 > 25 → swap → [34, 25, 64, 12, 22, 11, 90]
         64 > 12 → swap → [34, 25, 12, 64, 22, 11, 90]
         64 > 22 → swap → [34, 25, 12, 22, 64, 11, 90]
         64 > 11 → swap → [34, 25, 12, 22, 11, 64, 90]
         64 < 90 → no swap
         → 90 is now at its correct position

Pass 2: Works on remaining unsorted part...
...and so on
```

---

## Code

### C

```c
#include <stdio.h>

void bubbleSort(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        int swapped = 0;
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
                swapped = 1;
            }
        }
        // If no swaps in this pass, array is already sorted
        if (!swapped) break;
    }
}

int main() {
    int arr[] = {64, 34, 25, 12, 22, 11, 90};
    int n = sizeof(arr) / sizeof(arr[0]);

    bubbleSort(arr, n);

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

void bubbleSort(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        bool swapped = false;
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                swap(arr[j], arr[j + 1]);
                swapped = true;
            }
        }
        if (!swapped) break;
    }
}

int main() {
    int arr[] = {64, 34, 25, 12, 22, 11, 90};
    int n = sizeof(arr) / sizeof(arr[0]);

    bubbleSort(arr, n);

    cout << "Sorted array: ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n - 1):
        swapped = False
        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:
            break
    return arr

arr = [64, 34, 25, 12, 22, 11, 90]
print("Sorted array:", bubble_sort(arr))
```

---

## Sample Output

```
Sorted array: 11 12 22 25 34 64 90
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| Best (already sorted) | O(n) | O(1) |
| Average | O(n²) | O(1) |
| Worst | O(n²) | O(1) |

**Stable:** Yes — equal elements maintain their original order.

---

## When to Use

- Very small arrays
- When simplicity matters more than speed
- Teaching/learning sorting concepts

---

[⬅ Back to Index](README.md)
