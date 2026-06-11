# 060 - Count Even and Odd Numbers in an Array

## Problem

Count how many even and odd numbers are in a given array.

**Example:**
- Input: `[1, 2, 3, 4, 5, 6]`
- Output: `Even: 3, Odd: 3`

---

## Logic

1. Loop through the array.
2. If `arr[i] % 2 == 0` → increment even counter.
3. Otherwise → increment odd counter.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int arr[] = {1, 2, 3, 4, 5, 6};
    int n = sizeof(arr) / sizeof(arr[0]);
    int even = 0, odd = 0;

    for (int i = 0; i < n; i++) {
        if (arr[i] % 2 == 0)
            even++;
        else
            odd++;
    }

    printf("Even: %d, Odd: %d\n", even, odd);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {1, 2, 3, 4, 5, 6};
    int n = sizeof(arr) / sizeof(arr[0]);
    int even = 0, odd = 0;

    for (int i = 0; i < n; i++) {
        if (arr[i] % 2 == 0)
            even++;
        else
            odd++;
    }

    cout << "Even: " << even << ", Odd: " << odd << endl;

    return 0;
}
```

### Python

```python
arr = [1, 2, 3, 4, 5, 6]

even = sum(1 for x in arr if x % 2 == 0)
odd = len(arr) - even

print(f"Even: {even}, Odd: {odd}")
```

---

## Sample Output

```
Even: 3, Odd: 3
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
