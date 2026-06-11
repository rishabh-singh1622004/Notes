# 162 - Count Set Bits (Number of 1s)

## Problem

Count the number of **set bits** (1s) in the binary representation of a given number.

Also known as **Hamming Weight** or **Population Count**.

**Example:**
- Input: `13` (binary: `1101`) → Output: `3`
- Input: `7` (binary: `111`) → Output: `3`
- Input: `16` (binary: `10000`) → Output: `1`

---

## Logic (Brian Kernighan's Algorithm)

The expression `n & (n - 1)` **clears the lowest set bit** of `n`.

```
n     = 13 = 1101
n - 1 = 12 = 1100
n & (n-1)  = 1100  → cleared last set bit, count = 1

n     = 12 = 1100
n - 1 = 11 = 1011
n & (n-1)  = 1000  → cleared last set bit, count = 2

n     = 8  = 1000
n - 1 = 7  = 0111
n & (n-1)  = 0000  → cleared last set bit, count = 3

n = 0 → Stop. Answer = 3
```

We repeat `n = n & (n - 1)` until `n` becomes 0. The number of iterations = number of set bits.

---

## Code

### C

```c
#include <stdio.h>

int countSetBits(int n) {
    int count = 0;
    while (n) {
        n = n & (n - 1);
        count++;
    }
    return count;
}

int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);

    printf("Number of set bits in %d = %d\n", n, countSetBits(n));

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int countSetBits(int n) {
    int count = 0;
    while (n) {
        n = n & (n - 1);
        count++;
    }
    return count;
}

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;

    cout << "Number of set bits in " << n << " = " << countSetBits(n) << endl;

    return 0;
}
```

### Python

```python
def count_set_bits(n):
    count = 0
    while n:
        n = n & (n - 1)
        count += 1
    return count

n = int(input("Enter a number: "))
print(f"Number of set bits in {n} = {count_set_bits(n)}")
```

---

## Sample Output

```
Enter a number: 13
Number of set bits in 13 = 3
```

```
Enter a number: 255
Number of set bits in 255 = 8
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time   | O(k) where k = number of set bits |
| Space  | O(1) |

This is faster than checking all bits one by one (O(log n)), since it only loops as many times as there are 1-bits.

---

[⬅ Back to Index](0-index.md)
