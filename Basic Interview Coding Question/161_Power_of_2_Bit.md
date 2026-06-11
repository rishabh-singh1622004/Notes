# 161 - Check if Number is Power of 2 (Bit Method)

## Problem

Check if a given number is a power of 2 using **bitwise operations**.

**Example:**
- Input: `16` → Output: `Yes` (2⁴ = 16)
- Input: `18` → Output: `No`
- Input: `1` → Output: `Yes` (2⁰ = 1)

---

## Logic

A power of 2 in binary has **exactly one bit set**:

```
1   = 0001
2   = 0010
4   = 0100
8   = 1000
16  = 10000
```

If `n` is a power of 2, then `n - 1` flips all bits after that single set bit:

```
n     = 16 = 10000
n - 1 = 15 = 01111
n & (n-1)  = 00000  ← Result is 0 → Power of 2!
```

**Rule:** `n > 0` and `n & (n - 1) == 0` → Power of 2.

---

## Code

### C

```c
#include <stdio.h>

int isPowerOfTwo(int n) {
    return (n > 0) && ((n & (n - 1)) == 0);
}

int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);

    if (isPowerOfTwo(n))
        printf("%d is a power of 2\n", n);
    else
        printf("%d is NOT a power of 2\n", n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

bool isPowerOfTwo(int n) {
    return (n > 0) && ((n & (n - 1)) == 0);
}

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;

    if (isPowerOfTwo(n))
        cout << n << " is a power of 2" << endl;
    else
        cout << n << " is NOT a power of 2" << endl;

    return 0;
}
```

### Python

```python
def is_power_of_two(n):
    return n > 0 and (n & (n - 1)) == 0

n = int(input("Enter a number: "))

if is_power_of_two(n):
    print(f"{n} is a power of 2")
else:
    print(f"{n} is NOT a power of 2")
```

---

## Sample Output

```
Enter a number: 16
16 is a power of 2
```

```
Enter a number: 18
18 is NOT a power of 2
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time   | O(1)  |
| Space  | O(1)  |

Only one bitwise AND and one comparison — constant time.

---

[⬅ Back to Index](0-index.md)
