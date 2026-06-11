# 172 - Octal to Decimal

## Problem

Convert a given octal (base 8) number to its decimal (base 10) representation.

**Example:**
- Input: `101`
- Output: `65`

---

## Logic

1. Start from the **rightmost** digit.
2. Multiply each digit by 8 raised to its position (starting from 0).
3. Sum all the values.

### How it works (visual):

```
Octal: 1 0 1
       ↓ ↓ ↓
       1×8² + 0×8¹ + 1×8⁰
     = 64 + 0 + 1
     = 65
```

---

## Code

### C

```c
#include <stdio.h>

int octalToDecimal(long long oct) {
    int decimal = 0, base = 1;

    while (oct > 0) {
        int lastDigit = oct % 10;
        decimal += lastDigit * base;
        base *= 8;
        oct /= 10;
    }

    return decimal;
}

int main() {
    long long oct = 101;
    printf("Decimal of %lld: %d\n", oct, octalToDecimal(oct));
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int octalToDecimal(long long oct) {
    int decimal = 0, base = 1;

    while (oct > 0) {
        int lastDigit = oct % 10;
        decimal += lastDigit * base;
        base *= 8;
        oct /= 10;
    }

    return decimal;
}

int main() {
    long long oct = 101;
    cout << "Decimal of " << oct << ": " << octalToDecimal(oct) << endl;
    return 0;
}
```

### Python

```python
def octal_to_decimal(octal):
    decimal = 0
    base = 1

    while octal > 0:
        last_digit = octal % 10
        decimal += last_digit * base
        base *= 8
        octal //= 10

    return decimal

octal = 101
print(f"Decimal of {octal}: {octal_to_decimal(octal)}")

# Built-in: int("101", 8) → 65
```

---

## Sample Output

```
Decimal of 101: 65
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| | O(d) | O(1) |

- **d** = number of digits in the octal number.
- No extra space needed.

---

[⬅ Back to Index](0-index.md)
