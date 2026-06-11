# 168 - Reverse Bits of a Number

## Problem

Reverse all bits of a given **unsigned 32-bit integer**.

**Example:**
- Input: `13` (binary: `00000000000000000000000000001101`)
- Output: `2952790016` (binary: `10110000000000000000000000000000`)

- Input: `1` → Output: `2147483648` (binary: `10000000...0`)

---

## Logic

Process each bit from right to left, and build the result from left to right:

1. Initialize `result = 0`
2. For each of the 32 bits:
   - Left-shift `result` by 1 (make room for next bit)
   - Add the last bit of `n` to `result` using `n & 1`
   - Right-shift `n` by 1 (move to next bit)

```
n = 13 = ...001101

Iteration 1: result = 0<<1 | 1 = 1,      n = 110
Iteration 2: result = 1<<1 | 0 = 10,     n = 11
Iteration 3: result = 10<<1 | 1 = 101,   n = 1
Iteration 4: result = 101<<1 | 1 = 1011, n = 0
... remaining 28 iterations shift result left with 0s
```

Final result: `10110000000000000000000000000000`

---

## Code

### C

```c
#include <stdio.h>
#include <stdint.h>

uint32_t reverseBits(uint32_t n) {
    uint32_t result = 0;
    for (int i = 0; i < 32; i++) {
        result = (result << 1) | (n & 1);
        n >>= 1;
    }
    return result;
}

int main() {
    uint32_t n;
    printf("Enter a number: ");
    scanf("%u", &n);

    uint32_t reversed = reverseBits(n);
    printf("Reversed bits: %u\n", reversed);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <cstdint>
using namespace std;

uint32_t reverseBits(uint32_t n) {
    uint32_t result = 0;
    for (int i = 0; i < 32; i++) {
        result = (result << 1) | (n & 1);
        n >>= 1;
    }
    return result;
}

int main() {
    uint32_t n;
    cout << "Enter a number: ";
    cin >> n;

    cout << "Reversed bits: " << reverseBits(n) << endl;

    return 0;
}
```

### Python

```python
def reverse_bits(n):
    result = 0
    for _ in range(32):
        result = (result << 1) | (n & 1)
        n >>= 1
    return result

n = int(input("Enter a number: "))
print(f"Reversed bits: {reverse_bits(n)}")
```

---

## Sample Output

```
Enter a number: 13
Reversed bits: 2952790016
```

```
Enter a number: 1
Reversed bits: 2147483648
```

---

## Dry Run for n = 6 (binary: 110)

| Step | n (binary) | Last bit | result (binary) |
|------|-----------|----------|-----------------|
| 1 | 110 | 0 | 0 |
| 2 | 11  | 1 | 01 |
| 3 | 1   | 1 | 011 |
| 4 | 0   | 0 | 0110 |
| ... | 0 | 0 | 01100...0 (32 bits) |

Result: `01100000000000000000000000000000` = `1610612736`

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time   | O(32) = O(1) — fixed 32 iterations |
| Space  | O(1)  |

---

[⬅ Back to Index](0-index.md)
