# 049 - Check if Number is Power of 2

## Problem

Check whether a given number is a power of 2.

**Example:**
- Input: `16` → Output: `Yes` (2⁴ = 16)
- Input: `10` → Output: `No`

---

## Logic

### Method 1: Keep Dividing by 2
If `n` is divisible by 2, keep dividing. If you reach 1 → power of 2.

### Method 2: Bit Trick (Best)
A power of 2 has exactly one bit set: `n & (n - 1) == 0`.

```
 8 = 1000
 7 = 0111
 & = 0000  → Power of 2 ✅

10 = 1010
 9 = 1001
 & = 1000  → Not Power of 2 ❌
```

---

## Code

### C

```c
#include <stdio.h>

int isPowerOf2(int n) {
    if (n <= 0) return 0;
    return (n & (n - 1)) == 0;
}

int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);

    if (isPowerOf2(n))
        printf("%d is a Power of 2\n", n);
    else
        printf("%d is Not a Power of 2\n", n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

bool isPowerOf2(int n) {
    if (n <= 0) return false;
    return (n & (n - 1)) == 0;
}

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;

    if (isPowerOf2(n))
        cout << n << " is a Power of 2" << endl;
    else
        cout << n << " is Not a Power of 2" << endl;

    return 0;
}
```

### Python

```python
def is_power_of_2(n):
    if n <= 0:
        return False
    return (n & (n - 1)) == 0

n = int(input("Enter a number: "))

if is_power_of_2(n):
    print(n, "is a Power of 2")
else:
    print(n, "is Not a Power of 2")
```

---

## Sample Output

```
Enter a number: 16
16 is a Power of 2

Enter a number: 10
10 is Not a Power of 2
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| Division | O(log n) | O(1) |
| Bit Trick | O(1) | O(1) |

---

[⬅ Back to Index](README.md)
