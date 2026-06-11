# 167 - Find Two Non-Repeating Elements

## Problem

In an array where every element appears **exactly twice** except **two elements** which appear only **once**, find those two unique elements.

**Example:**
- Input: `[1, 2, 3, 2, 1, 4]` → Output: `3 and 4`
- Input: `[2, 4, 7, 9, 2, 4]` → Output: `7 and 9`

---

## Logic

**Step 1:** XOR all elements → gives `x ^ y` (where x, y are the two unique numbers).

```
1 ^ 2 ^ 3 ^ 2 ^ 1 ^ 4 = 3 ^ 4 = 7 (0111)
```

**Step 2:** Find any set bit in `xor_val`. This bit is different in x and y.  
Use `xor_val & (-xor_val)` to isolate the **rightmost set bit**.

```
xor_val     = 0111
-xor_val    = ...1001 (two's complement)
rightmost   = 0001
```

**Step 3:** Divide all numbers into two groups based on whether that bit is set or not. XOR within each group separately.

- Group 1 (bit set): numbers where that bit = 1 → XOR gives one unique number
- Group 2 (bit not set): numbers where that bit = 0 → XOR gives the other unique number

Since the two unique numbers differ at this bit, they land in **different groups**. Paired numbers always land in the **same group** and cancel out.

---

## Code

### C

```c
#include <stdio.h>

void findTwoNonRepeating(int arr[], int n, int *x, int *y) {
    int xor_val = 0;
    for (int i = 0; i < n; i++)
        xor_val ^= arr[i];

    // Get rightmost set bit
    int set_bit = xor_val & (-xor_val);

    *x = 0;
    *y = 0;
    for (int i = 0; i < n; i++) {
        if (arr[i] & set_bit)
            *x ^= arr[i];
        else
            *y ^= arr[i];
    }
}

int main() {
    int arr[] = {1, 2, 3, 2, 1, 4};
    int n = sizeof(arr) / sizeof(arr[0]);
    int x, y;

    findTwoNonRepeating(arr, n, &x, &y);

    printf("Two non-repeating elements: %d and %d\n", x, y);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

pair<int, int> findTwoNonRepeating(int arr[], int n) {
    int xor_val = 0;
    for (int i = 0; i < n; i++)
        xor_val ^= arr[i];

    int set_bit = xor_val & (-xor_val);

    int x = 0, y = 0;
    for (int i = 0; i < n; i++) {
        if (arr[i] & set_bit)
            x ^= arr[i];
        else
            y ^= arr[i];
    }
    return {x, y};
}

int main() {
    int arr[] = {1, 2, 3, 2, 1, 4};
    int n = sizeof(arr) / sizeof(arr[0]);

    auto [x, y] = findTwoNonRepeating(arr, n);

    cout << "Two non-repeating elements: " << x << " and " << y << endl;

    return 0;
}
```

### Python

```python
def find_two_non_repeating(arr):
    xor_val = 0
    for num in arr:
        xor_val ^= num

    # Rightmost set bit
    set_bit = xor_val & (-xor_val)

    x, y = 0, 0
    for num in arr:
        if num & set_bit:
            x ^= num
        else:
            y ^= num

    return x, y

arr = [1, 2, 3, 2, 1, 4]
x, y = find_two_non_repeating(arr)
print(f"Two non-repeating elements: {x} and {y}")
```

---

## Sample Output

```
Two non-repeating elements: 3 and 4
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time   | O(n)  |
| Space  | O(1)  |

Two passes through the array, no extra data structures needed.

---

[⬅ Back to Index](0-index.md)
