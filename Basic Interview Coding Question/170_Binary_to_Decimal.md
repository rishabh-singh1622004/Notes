# 170 - Binary to Decimal

## Problem

Convert a given binary (base 2) number to its decimal (base 10) representation.

**Example:**
- Input: `1101`
- Output: `13`

---

## Logic

1. Start from the **rightmost** digit (LSB).
2. Multiply each digit by 2 raised to its position (starting from 0).
3. Sum all the values.

### How it works (visual):

```
Binary: 1 1 0 1
        ↓ ↓ ↓ ↓
        1×2³ + 1×2² + 0×2¹ + 1×2⁰
      = 8 + 4 + 0 + 1
      = 13
```

---

## Code

### C

```c
#include <stdio.h>

int binaryToDecimal(long long bin) {
    int decimal = 0, base = 1;

    while (bin > 0) {
        int lastDigit = bin % 10;
        decimal += lastDigit * base;
        base *= 2;
        bin /= 10;
    }

    return decimal;
}

int main() {
    long long bin = 1101;
    printf("Decimal of %lld: %d\n", bin, binaryToDecimal(bin));
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int binaryToDecimal(long long bin) {
    int decimal = 0, base = 1;

    while (bin > 0) {
        int lastDigit = bin % 10;
        decimal += lastDigit * base;
        base *= 2;
        bin /= 10;
    }

    return decimal;
}

int main() {
    long long bin = 1101;
    cout << "Decimal of " << bin << ": " << binaryToDecimal(bin) << endl;
    return 0;
}
```

### Python

```python
def binary_to_decimal(binary):
    decimal = 0
    base = 1

    while binary > 0:
        last_digit = binary % 10
        decimal += last_digit * base
        base *= 2
        binary //= 10

    return decimal

binary = 1101
print(f"Decimal of {binary}: {binary_to_decimal(binary)}")

# Built-in: int("1101", 2) → 13
```

---

## Sample Output

```
Decimal of 1101: 13
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| | O(d) | O(1) |

- **d** = number of digits in the binary number.
- No extra space needed.

---

[⬅ Back to Index](0-index.md)
