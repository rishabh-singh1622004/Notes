# 083 - Radix Sort

## Problem

Sort an array of non-negative integers using Radix Sort.

**Example:**
- Input: `[170, 45, 75, 90, 802, 24, 2, 66]`
- Output: `[2, 24, 45, 66, 75, 90, 170, 802]`

---

## Logic

1. Find the **maximum** number to know the number of digits.
2. Do **Counting Sort** for each digit position (units, tens, hundreds, ...).
3. Start from the **least significant digit** (rightmost) to the **most significant digit**.

### How it works (visual):

```
Original: [170, 45, 75, 90, 802, 24, 2, 66]

Sort by units place (1s):
[170, 90, 802, 2, 24, 45, 75, 66]

Sort by tens place (10s):
[802, 2, 24, 45, 66, 170, 75, 90]

Sort by hundreds place (100s):
[2, 24, 45, 66, 75, 90, 170, 802]
```

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

void countingSortByDigit(int arr[], int n, int exp) {
    int output[n];
    int count[10] = {0};

    for (int i = 0; i < n; i++)
        count[(arr[i] / exp) % 10]++;

    for (int i = 1; i < 10; i++)
        count[i] += count[i - 1];

    for (int i = n - 1; i >= 0; i--) {
        output[count[(arr[i] / exp) % 10] - 1] = arr[i];
        count[(arr[i] / exp) % 10]--;
    }

    for (int i = 0; i < n; i++)
        arr[i] = output[i];
}

void radixSort(int arr[], int n) {
    int max = arr[0];
    for (int i = 1; i < n; i++)
        if (arr[i] > max)
            max = arr[i];

    for (int exp = 1; max / exp > 0; exp *= 10)
        countingSortByDigit(arr, n, exp);
}

int main() {
    int arr[] = {170, 45, 75, 90, 802, 24, 2, 66};
    int n = sizeof(arr) / sizeof(arr[0]);

    radixSort(arr, n);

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
#include <algorithm>
using namespace std;

void countingSortByDigit(int arr[], int n, int exp) {
    int output[n];
    int count[10] = {0};

    for (int i = 0; i < n; i++)
        count[(arr[i] / exp) % 10]++;

    for (int i = 1; i < 10; i++)
        count[i] += count[i - 1];

    for (int i = n - 1; i >= 0; i--) {
        output[count[(arr[i] / exp) % 10] - 1] = arr[i];
        count[(arr[i] / exp) % 10]--;
    }

    for (int i = 0; i < n; i++)
        arr[i] = output[i];
}

void radixSort(int arr[], int n) {
    int maxVal = *max_element(arr, arr + n);

    for (int exp = 1; maxVal / exp > 0; exp *= 10)
        countingSortByDigit(arr, n, exp);
}

int main() {
    int arr[] = {170, 45, 75, 90, 802, 24, 2, 66};
    int n = sizeof(arr) / sizeof(arr[0]);

    radixSort(arr, n);

    cout << "Sorted array: ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
def counting_sort_by_digit(arr, exp):
    n = len(arr)
    output = [0] * n
    count = [0] * 10

    for num in arr:
        index = (num // exp) % 10
        count[index] += 1

    for i in range(1, 10):
        count[i] += count[i - 1]

    for i in range(n - 1, -1, -1):
        index = (arr[i] // exp) % 10
        output[count[index] - 1] = arr[i]
        count[index] -= 1

    for i in range(n):
        arr[i] = output[i]

def radix_sort(arr):
    max_val = max(arr)
    exp = 1

    while max_val // exp > 0:
        counting_sort_by_digit(arr, exp)
        exp *= 10

    return arr

arr = [170, 45, 75, 90, 802, 24, 2, 66]
print("Sorted array:", radix_sort(arr))
```

---

## Sample Output

```
Sorted array: 2 24 45 66 75 90 170 802
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| All | O(d × (n + k)) | O(n + k) |

> Where `d` = number of digits in max element, `k` = base (10 for decimal).

**Stable:** Yes  
**Not comparison-based.**

---

## When to Use

- Large datasets with numbers in a fixed digit range
- When all numbers have roughly the same number of digits
- Sorting strings of equal length

---

[⬅ Back to Index](README.md)
