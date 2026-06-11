# 077 - Selection Sort

## Problem

Sort an array in ascending order using Selection Sort.

**Example:**
- Input: `[64, 25, 12, 22, 11]`
- Output: `[11, 12, 22, 25, 64]`

---

## Logic

1. Find the **minimum** element in the unsorted part.
2. **Swap** it with the first element of the unsorted part.
3. Move the boundary of the sorted part one step right.
4. Repeat until the array is sorted.

### How it works (visual):

```
[64, 25, 12, 22, 11]  → min = 11 → swap with 64
[11, 25, 12, 22, 64]  → min = 12 → swap with 25
[11, 12, 25, 22, 64]  → min = 22 → swap with 25
[11, 12, 22, 25, 64]  → min = 25 → already in place
[11, 12, 22, 25, 64]  → Sorted!
```

---

## Code

### C

```c
#include <stdio.h>

void selectionSort(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        int minIdx = i;
        for (int j = i + 1; j < n; j++) {
            if (arr[j] < arr[minIdx])
                minIdx = j;
        }
        // Swap minimum element with first unsorted element
        int temp = arr[i];
        arr[i] = arr[minIdx];
        arr[minIdx] = temp;
    }
}

int main() {
    int arr[] = {64, 25, 12, 22, 11};
    int n = sizeof(arr) / sizeof(arr[0]);

    selectionSort(arr, n);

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

void selectionSort(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        int minIdx = i;
        for (int j = i + 1; j < n; j++) {
            if (arr[j] < arr[minIdx])
                minIdx = j;
        }
        swap(arr[i], arr[minIdx]);
    }
}

int main() {
    int arr[] = {64, 25, 12, 22, 11};
    int n = sizeof(arr) / sizeof(arr[0]);

    selectionSort(arr, n);

    cout << "Sorted array: ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
def selection_sort(arr):
    n = len(arr)
    for i in range(n - 1):
        min_idx = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j
        arr[i], arr[min_idx] = arr[min_idx], arr[i]
    return arr

arr = [64, 25, 12, 22, 11]
print("Sorted array:", selection_sort(arr))
```

---

## Sample Output

```
Sorted array: 11 12 22 25 64
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| Best | O(n²) | O(1) |
| Average | O(n²) | O(1) |
| Worst | O(n²) | O(1) |

**Stable:** No — swapping can change the order of equal elements.  
**Advantage:** Minimum number of swaps (at most `n-1` swaps).

---

## When to Use

- When memory writes are expensive (fewer swaps than Bubble Sort)
- Small arrays
- When simplicity is needed

---

[⬅ Back to Index](README.md)
