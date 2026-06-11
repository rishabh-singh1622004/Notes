# 092 – Find Square Root Using Binary Search

## Problem
Find the **integer square root** (floor value) of a given non-negative number without using any built-in sqrt function.

**Example:**
```
Input: 26
Output: 5  (because 5² = 25 ≤ 26 and 6² = 36 > 26)

Input: 49
Output: 7  (because 7² = 49)
```

---

## Logic

Use **Binary Search** on the answer range `[0, n]`:

1. Set `low = 0`, `high = n`.
2. Find `mid = (low + high) / 2`.
3. If `mid * mid == n` → exact square root found.
4. If `mid * mid < n` → `mid` could be answer, search right (`low = mid + 1`).
5. If `mid * mid > n` → too big, search left (`high = mid - 1`).

```
Input: 26

Step 1: low=0, high=26, mid=13 → 13*13=169 > 26 → go left
Step 2: low=0, high=12, mid=6  → 6*6=36 > 26  → go left
Step 3: low=0, high=5,  mid=2  → 2*2=4 < 26   → ans=2, go right
Step 4: low=3, high=5,  mid=4  → 4*4=16 < 26  → ans=4, go right
Step 5: low=5, high=5,  mid=5  → 5*5=25 < 26  → ans=5, go right
Step 6: low=6, high=5 → stop

Answer = 5
```

---

## Code

### C
```c
#include <stdio.h>

int mySqrt(int n) {
    if (n == 0 || n == 1)
        return n;

    int low = 1, high = n, ans = 0;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (mid == n / mid)         // avoids overflow vs mid*mid==n
            return mid;
        else if (mid < n / mid) {
            ans = mid;
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    return ans;
}

int main() {
    int n = 26;
    printf("Square root of %d = %d\n", n, mySqrt(n));

    n = 49;
    printf("Square root of %d = %d\n", n, mySqrt(n));

    return 0;
}
```

### C++
```cpp
#include <iostream>
using namespace std;

int mySqrt(int n) {
    if (n == 0 || n == 1)
        return n;

    int low = 1, high = n, ans = 0;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (mid == n / mid)
            return mid;
        else if (mid < n / mid) {
            ans = mid;
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    return ans;
}

int main() {
    int n = 26;
    cout << "Square root of " << n << " = " << mySqrt(n) << endl;

    n = 49;
    cout << "Square root of " << n << " = " << mySqrt(n) << endl;

    return 0;
}
```

### Python
```python
def my_sqrt(n):
    if n < 2:
        return n

    low, high, ans = 1, n, 0

    while low <= high:
        mid = (low + high) // 2

        if mid * mid == n:
            return mid
        elif mid * mid < n:
            ans = mid
            low = mid + 1
        else:
            high = mid - 1

    return ans

print(f"Square root of 26 = {my_sqrt(26)}")
print(f"Square root of 49 = {my_sqrt(49)}")
print(f"Square root of 100 = {my_sqrt(100)}")
```

---

## Sample Output
```
Square root of 26 = 5
Square root of 49 = 7
Square root of 100 = 10
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(log n) |
| Space | O(1) |

---

## Overflow Note (C/C++)

Using `mid * mid` can cause **integer overflow** for large numbers.  
Instead use: `mid == n / mid` and `mid < n / mid` to avoid overflow safely.

---

## Searching Algorithms — Summary

| # | Algorithm | Time (Best) | Time (Worst) | Space | Array Requirement |
|---|-----------|------------|-------------|-------|-------------------|
| 085 | Linear Search | O(1) | O(n) | O(1) | Any |
| 086 | Binary Search (Iterative) | O(1) | O(log n) | O(1) | Sorted |
| 087 | Binary Search (Recursive) | O(1) | O(log n) | O(log n) | Sorted |
| 088 | First & Last Occurrence | O(log n) | O(log n) | O(1) | Sorted |
| 089 | Count in Sorted Array | O(log n) | O(log n) | O(1) | Sorted |
| 090 | Search in Rotated Array | O(1) | O(log n) | O(1) | Rotated Sorted |
| 091 | Find Peak Element | O(1) | O(log n) | O(1) | Any |
| 092 | Square Root (Binary Search) | O(1) | O(log n) | O(1) | N/A (number) |

---

[⬅ Back to Index](0-index.md)
