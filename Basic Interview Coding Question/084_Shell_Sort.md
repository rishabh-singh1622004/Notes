# 084 - Shell Sort

## Problem

Sort an array using Shell Sort (an improved version of Insertion Sort).

**Example:**
- Input: `[12, 34, 54, 2, 3]`
- Output: `[2, 3, 12, 34, 54]`

---

## Logic

Shell Sort improves Insertion Sort by comparing elements that are **far apart** first, then gradually reducing the gap.

1. Start with a large **gap** (usually `n/2`).
2. Do a gapped insertion sort — compare elements `gap` positions apart.
3. Reduce the gap by half: `gap = gap / 2`.
4. Repeat until `gap = 1` (which becomes a regular Insertion Sort, but on a nearly sorted array).

### How it works (visual):

```
Array: [12, 34, 54, 2, 3]   n = 5

Gap = 2:
  Compare arr[0] with arr[2]: 12 vs 54 → OK
  Compare arr[1] with arr[3]: 34 vs 2  → swap → [12, 2, 54, 34, 3]
  Compare arr[2] with arr[4]: 54 vs 3  → swap → [12, 2, 3, 34, 54]

Gap = 1:
  Regular Insertion Sort on nearly sorted array
  [2, 3, 12, 34, 54]  → Sorted!
```

---

## Code

### C

```c
#include <stdio.h>

void shellSort(int arr[], int n) {
    for (int gap = n / 2; gap > 0; gap /= 2) {
        for (int i = gap; i < n; i++) {
            int temp = arr[i];
            int j;

            for (j = i; j >= gap && arr[j - gap] > temp; j -= gap) {
                arr[j] = arr[j - gap];
            }
            arr[j] = temp;
        }
    }
}

int main() {
    int arr[] = {12, 34, 54, 2, 3};
    int n = sizeof(arr) / sizeof(arr[0]);

    shellSort(arr, n);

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

void shellSort(int arr[], int n) {
    for (int gap = n / 2; gap > 0; gap /= 2) {
        for (int i = gap; i < n; i++) {
            int temp = arr[i];
            int j;

            for (j = i; j >= gap && arr[j - gap] > temp; j -= gap) {
                arr[j] = arr[j - gap];
            }
            arr[j] = temp;
        }
    }
}

int main() {
    int arr[] = {12, 34, 54, 2, 3};
    int n = sizeof(arr) / sizeof(arr[0]);

    shellSort(arr, n);

    cout << "Sorted array: ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
def shell_sort(arr):
    n = len(arr)
    gap = n // 2

    while gap > 0:
        for i in range(gap, n):
            temp = arr[i]
            j = i

            while j >= gap and arr[j - gap] > temp:
                arr[j] = arr[j - gap]
                j -= gap

            arr[j] = temp

        gap //= 2

    return arr

arr = [12, 34, 54, 2, 3]
print("Sorted array:", shell_sort(arr))
```

---

## Sample Output

```
Sorted array: 2 3 12 34 54
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| Best | O(n log n) | O(1) |
| Average | O(n^1.25) to O(n^1.5) | O(1) |
| Worst | O(n²) | O(1) |

> Actual complexity depends on the gap sequence used.

**Stable:** No  
**In-Place:** Yes

---

## When to Use

- Medium-sized arrays
- When you want better than O(n²) without the complexity of Merge/Quick Sort
- Embedded systems (simple, in-place, no recursion)

---

## Sorting Algorithms Comparison Table

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Radix Sort | O(d(n+k)) | O(d(n+k)) | O(d(n+k)) | O(n+k) | Yes |
| Shell Sort | O(n log n) | O(n^1.25) | O(n²) | O(1) | No |

---

[⬅ Back to Index](README.md)
