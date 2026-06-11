# 081 - Counting Sort

## Problem

Sort an array of non-negative integers using Counting Sort.

**Example:**
- Input: `[4, 2, 2, 8, 3, 3, 1]`
- Output: `[1, 2, 2, 3, 3, 4, 8]`

---

## Logic

1. Find the **maximum** element in the array.
2. Create a **count array** of size `max + 1`, initialized to 0.
3. Count the frequency of each element.
4. Rebuild the sorted array using the counts.

### How it works (visual):

```
Input:  [4, 2, 2, 8, 3, 3, 1]

Count array (index = value, value = frequency):
Index:  0  1  2  3  4  5  6  7  8
Count:  0  1  2  2  1  0  0  0  1

Rebuild: 1, 2, 2, 3, 3, 4, 8
```

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

void countingSort(int arr[], int n) {
    // Find max element
    int max = arr[0];
    for (int i = 1; i < n; i++) {
        if (arr[i] > max)
            max = arr[i];
    }

    // Create count array
    int count[max + 1];
    memset(count, 0, sizeof(count));

    // Count frequencies
    for (int i = 0; i < n; i++)
        count[arr[i]]++;

    // Rebuild sorted array
    int idx = 0;
    for (int i = 0; i <= max; i++) {
        while (count[i] > 0) {
            arr[idx++] = i;
            count[i]--;
        }
    }
}

int main() {
    int arr[] = {4, 2, 2, 8, 3, 3, 1};
    int n = sizeof(arr) / sizeof(arr[0]);

    countingSort(arr, n);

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
#include <vector>
#include <algorithm>
using namespace std;

void countingSort(int arr[], int n) {
    int maxVal = *max_element(arr, arr + n);

    vector<int> count(maxVal + 1, 0);

    for (int i = 0; i < n; i++)
        count[arr[i]]++;

    int idx = 0;
    for (int i = 0; i <= maxVal; i++) {
        while (count[i] > 0) {
            arr[idx++] = i;
            count[i]--;
        }
    }
}

int main() {
    int arr[] = {4, 2, 2, 8, 3, 3, 1};
    int n = sizeof(arr) / sizeof(arr[0]);

    countingSort(arr, n);

    cout << "Sorted array: ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
def counting_sort(arr):
    if not arr:
        return arr

    max_val = max(arr)
    count = [0] * (max_val + 1)

    for num in arr:
        count[num] += 1

    result = []
    for i in range(len(count)):
        result.extend([i] * count[i])

    return result

arr = [4, 2, 2, 8, 3, 3, 1]
print("Sorted array:", counting_sort(arr))
```

---

## Sample Output

```
Sorted array: 1 2 2 3 3 4 8
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| All | O(n + k) | O(k) |

> Where `k` = range of input (max element value).

**Stable:** Yes (with proper implementation)  
**Not comparison-based** — beats O(n log n) for small ranges.

---

## When to Use

- Numbers are in a small range (e.g., ages 0-150, grades 0-100)
- Non-negative integers only
- When O(n) time is needed and range is manageable

---

[⬅ Back to Index](README.md)
