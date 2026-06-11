# 058 - Sum of All Elements in an Array

## Problem

Find the sum of all elements in an array.

**Example:**
- Input: `[1, 2, 3, 4, 5]`
- Output: `15`

---

## Logic

1. Initialize `sum = 0`.
2. Loop through the array.
3. Add each element to `sum`.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int n = sizeof(arr) / sizeof(arr[0]);
    int sum = 0;

    for (int i = 0; i < n; i++)
        sum += arr[i];

    printf("Sum = %d\n", sum);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int n = sizeof(arr) / sizeof(arr[0]);
    int sum = 0;

    for (int i = 0; i < n; i++)
        sum += arr[i];

    cout << "Sum = " << sum << endl;

    return 0;
}
```

### Python

```python
arr = [1, 2, 3, 4, 5]

print("Sum =", sum(arr))
```

---

## Sample Output

```
Sum = 15
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
