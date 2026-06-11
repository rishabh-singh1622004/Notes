# 074 - Separate Positive and Negative Numbers

## Problem

Rearrange an array so that all negative numbers come first, followed by all positive numbers.

**Example:**
- Input: `[1, -2, 3, -4, 5, -6]`
- Output: `[-2, -4, -6, 1, 3, 5]`

---

## Logic (Two Pointer / Partition)

1. Use a pointer `j = 0` for the next negative position.
2. Traverse the array — whenever a negative number is found, swap it with `arr[j]` and increment `j`.
3. After traversal, all negatives are at the front.

---

## Code

### C

```c
#include <stdio.h>

void separate(int arr[], int n) {
    int j = 0;
    for (int i = 0; i < n; i++) {
        if (arr[i] < 0) {
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
            j++;
        }
    }
}

int main() {
    int arr[] = {1, -2, 3, -4, 5, -6};
    int n = 6;

    separate(arr, n);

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

void separate(int arr[], int n) {
    int j = 0;
    for (int i = 0; i < n; i++) {
        if (arr[i] < 0) {
            swap(arr[i], arr[j]);
            j++;
        }
    }
}

int main() {
    int arr[] = {1, -2, 3, -4, 5, -6};
    int n = 6;

    separate(arr, n);

    cout << "Result: ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;

    return 0;
}
```

### Python

```python
arr = [1, -2, 3, -4, 5, -6]

negatives = [x for x in arr if x < 0]
positives = [x for x in arr if x >= 0]

result = negatives + positives
print("Result:", result)
```

---

## Sample Output

```
Result: -2 -4 -6 1 3 5
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| C / C++ (In-place) | O(n) | O(1) |
| Python (New list) | O(n) | O(n) |

---

[⬅ Back to Index](README.md)
