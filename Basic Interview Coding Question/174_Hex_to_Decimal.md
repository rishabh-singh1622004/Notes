# 174 - Hexadecimal to Decimal

## Problem

Convert a given hexadecimal (base 16) number to its decimal (base 10) representation.

**Example:**
- Input: `"1A3"`
- Output: `419`

---

## Logic

1. Start from the **rightmost** character.
2. Convert each hex character to its numeric value (0–9 or A=10, B=11, ..., F=15).
3. Multiply by 16 raised to its position (starting from 0).
4. Sum all the values.

### How it works (visual):

```
Hex: 1 A 3
     ↓ ↓ ↓
     1×16² + 10×16¹ + 3×16⁰
   = 256 + 160 + 3
   = 419
```

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int hexCharToValue(char c) {
    if (c >= '0' && c <= '9') return c - '0';
    if (c >= 'A' && c <= 'F') return c - 'A' + 10;
    if (c >= 'a' && c <= 'f') return c - 'a' + 10;
    return -1;
}

int hexToDecimal(char hex[]) {
    int decimal = 0, base = 1;
    int len = strlen(hex);

    for (int i = len - 1; i >= 0; i--) {
        decimal += hexCharToValue(hex[i]) * base;
        base *= 16;
    }

    return decimal;
}

int main() {
    char hex[] = "1A3";
    printf("Decimal of %s: %d\n", hex, hexToDecimal(hex));
    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

int hexToDecimal(string hex) {
    int decimal = 0, base = 1;

    for (int i = hex.length() - 1; i >= 0; i--) {
        int val;
        if (hex[i] >= '0' && hex[i] <= '9')
            val = hex[i] - '0';
        else if (hex[i] >= 'A' && hex[i] <= 'F')
            val = hex[i] - 'A' + 10;
        else
            val = hex[i] - 'a' + 10;

        decimal += val * base;
        base *= 16;
    }

    return decimal;
}

int main() {
    string hex = "1A3";
    cout << "Decimal of " << hex << ": " << hexToDecimal(hex) << endl;
    return 0;
}
```

### Python

```python
def hex_to_decimal(hex_str):
    decimal = 0
    base = 1

    for ch in reversed(hex_str):
        if '0' <= ch <= '9':
            val = ord(ch) - ord('0')
        elif 'A' <= ch <= 'F':
            val = ord(ch) - ord('A') + 10
        else:
            val = ord(ch) - ord('a') + 10

        decimal += val * base
        base *= 16

    return decimal

hex_str = "1A3"
print(f"Decimal of {hex_str}: {hex_to_decimal(hex_str)}")

# Built-in: int("1A3", 16) → 419
```

---

## Sample Output

```
Decimal of 1A3: 419
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| | O(d) | O(1) |

- **d** = number of characters in the hex string.
- No extra space needed.

---

[⬅ Back to Index](0-index.md)
