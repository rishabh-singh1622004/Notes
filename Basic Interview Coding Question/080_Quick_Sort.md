# 080 - Quick Sort

## Problem

Sort an array using Quick Sort (Divide and Conquer approach).

**Example:**
- Input: `[10, 7, 8, 9, 1, 5]`
- Output: `[1, 5, 7, 8, 9, 10]`

---

## Logic

1. Pick a **pivot** element (here we use the last element).
2. **Partition** the array:
   - Elements smaller than pivot go to the left.
   - Elements greater than pivot go to the right.
3. The pivot is now in its correct sorted position.
4. Recursively apply the same on left and right subarrays.

### How it works (visual):

```
[10, 7, 8, 9, 1, 5]   pivot = 5

Partition: elements < 5 | 5 | elements > 5
[1, 5, 8, 9, 10, 7]    pivot 5 at index 1

Left:  [1]              → already sorted
Right: [8, 9, 10, 7]    → continue sorting...
```

---

## Code

### C

```c
#include <stdio.h>

int partition(int arr[], int low, int high) {
    int pivot = arr[high];
    int i = low - 1;

    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            i++;
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
        }
    }

    // Place pivot at correct position
    int temp = arr[i + 1];
    arr[i + 1] = arr[high];
    arr[high] = temp;

    return i + 1;
}

void quickSort(int arr[], int low, int high) {
    if (low < high) {
        int pi = partition(arr, low, high);
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}

int main() {
    int arr[] = {10, 7, 8, 9, 1, 5};
    int n = sizeof(arr) / sizeof(arr[0]);

    quickSort(arr, 0, n - 1);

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

int partition(int arr[], int low, int high) {
    int pivot = arr[high];
    int i = low - 1;

    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            i++;
            swap(arr[i], arr[j]);
        }
    }
    swap(arr[i + 1], arr[high]);
    return i + 1;
}

void quickSort(int arr[], int low, int high) {
    if (low < high) {
        int pi = partition(arr, low, high);
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}

int main() {
    int arr[] = {10, 7, 8, 9, 1, 5};
    int n = sizeof(arr) / sizeof(arr[0]);

    quickSort(arr, 0, n - 1);

    cout << "Sorted array: ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
def quick_sort(arr):
    if len(arr) <= 1:
        return arr

    pivot = arr[-1]
    left = [x for x in arr[:-1] if x <= pivot]
    right = [x for x in arr[:-1] if x > pivot]

    return quick_sort(left) + [pivot] + quick_sort(right)

arr = [10, 7, 8, 9, 1, 5]
print("Sorted array:", quick_sort(arr))
```

---

## Sample Output

```
Sorted array: 1 5 7 8 9 10
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| Best | O(n log n) | O(log n) |
| Average | O(n log n) | O(log n) |
| Worst (already sorted) | O(n²) | O(n) |

**Stable:** No  
**In-Place:** Yes (ignoring recursion stack)

---

## Quick Sort vs Merge Sort

| Feature | Quick Sort | Merge Sort |
|---------|-----------|------------|
| Avg Time | O(n log n) | O(n log n) |
| Worst Time | O(n²) | O(n log n) |
| Space | O(log n) | O(n) |
| Stable | No | Yes |
| In-Place | Yes | No |

---

## When to Use

- General-purpose sorting (most common in practice)
- When average performance matters more than worst-case
- Arrays (not ideal for linked lists)

---

[⬅ Back to Index](README.md)
