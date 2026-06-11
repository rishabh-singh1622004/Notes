# 164 - Find the Odd Occurring Element

## Problem

In an array where every element appears an **even number of times** except one element which appears an **odd number of times**, find that element.

**Example:**
- Input: `[1, 2, 3, 2, 3, 1, 3]` → Output: `3`
- Input: `[5, 7, 5]` → Output: `7`

---

## Logic

**XOR all elements** of the array.

XOR properties:
- `a ^ a = 0` (same numbers cancel out)
- `a ^ 0 = a` (XOR with 0 gives the number itself)
- XOR is **commutative** and **associative**

So all even-occurring elements cancel to 0, leaving only the odd-occurring element.

```
[1, 2, 3, 2, 3, 1, 3]

1 ^ 2 ^ 3 ^ 2 ^ 3 ^ 1 ^ 3
= (1 ^ 1) ^ (2 ^ 2) ^ (3 ^ 3) ^ 3
= 0 ^ 0 ^ 0 ^ 3
= 3
```

---

## Code

### C

```c
#include <stdio.h>

int findOddOccurring(int arr[], int n) {
    int result = 0;
    for (int i = 0; i < n; i++)
        result ^= arr[i];
    return result;
}

int main() {
    int arr[] = {1, 2, 3, 2, 3, 1, 3};
    int n = sizeof(arr) / sizeof(arr[0]);

    printf("Odd occurring element: %d\n", findOddOccurring(arr, n));

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int findOddOccurring(int arr[], int n) {
    int result = 0;
    for (int i = 0; i < n; i++)
        result ^= arr[i];
    return result;
}

int main() {
    int arr[] = {1, 2, 3, 2, 3, 1, 3};
    int n = sizeof(arr) / sizeof(arr[0]);

    cout << "Odd occurring element: " << findOddOccurring(arr, n) << endl;

    return 0;
}
```

### Python

```python
def find_odd_occurring(arr):
    result = 0
    for num in arr:
        result ^= num
    return result

arr = [1, 2, 3, 2, 3, 1, 3]
print(f"Odd occurring element: {find_odd_occurring(arr)}")
```

---

## Sample Output

```
Odd occurring element: 3
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time   | O(n)  |
| Space  | O(1)  |

No extra data structures needed — just a single variable. Much better than using a hash map (O(n) space).

---

[⬅ Back to Index](0-index.md)
