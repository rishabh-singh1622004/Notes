# 175 - Binary to Octal

## Problem

Convert a given binary (base 2) number to its octal (base 8) representation.

**Example:**
- Input: `110101`
- Output: `65`

---

## Logic

**Approach: Binary → Decimal → Octal**

1. Convert binary to decimal first.
2. Then convert decimal to octal.

**Direct Approach (Group of 3 bits):**

1. Pad the binary number with leading zeros so its length is a multiple of 3.
2. Group digits into sets of 3 from **right to left**.
3. Convert each group of 3 bits to its octal digit (0–7).

### How it works (visual):

```
Binary:  110 101
          ↓   ↓
          6   5

Octal: 65

Group-wise:
  110 → 1×4 + 1×2 + 0×1 = 6
  101 → 1×4 + 0×2 + 1×1 = 5
```

---

## Code

### C

```c
#include <stdio.h>

int binaryToDecimal(long long bin) {
    int decimal = 0, base = 1;
    while (bin > 0) {
        decimal += (bin % 10) * base;
        base *= 2;
        bin /= 10;
    }
    return decimal;
}

void decimalToOctal(int n) {
    int octal[32], i = 0;

    if (n == 0) {
        printf("0");
        return;
    }

    while (n > 0) {
        octal[i++] = n % 8;
        n /= 8;
    }

    for (int j = i - 1; j >= 0; j--)
        printf("%d", octal[j]);
}

int main() {
    long long binary = 110101;
    int decimal = binaryToDecimal(binary);

    printf("Octal of %lld: ", binary);
    decimalToOctal(decimal);
    printf("\n");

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
        decimal += (bin % 10) * base;
        base *= 2;
        bin /= 10;
    }
    return decimal;
}

string decimalToOctal(int n) {
    if (n == 0) return "0";
    string octal = "";
    while (n > 0) {
        octal = char('0' + n % 8) + octal;
        n /= 8;
    }
    return octal;
}

int main() {
    long long binary = 110101;
    int decimal = binaryToDecimal(binary);

    cout << "Octal of " << binary << ": " << decimalToOctal(decimal) << endl;
    return 0;
}
```

### Python

```python
def binary_to_octal(binary):
    # Step 1: Binary → Decimal
    decimal = 0
    base = 1
    while binary > 0:
        decimal += (binary % 10) * base
        base *= 2
        binary //= 10

    # Step 2: Decimal → Octal
    if decimal == 0:
        return "0"
    octal = ""
    while decimal > 0:
        octal = str(decimal % 8) + octal
        decimal //= 8

    return octal

binary = 110101
print(f"Octal of {binary}: {binary_to_octal(binary)}")

# Built-in: oct(int("110101", 2)) → '0o65'
```

---

## Sample Output

```
Octal of 110101: 65
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| | O(d) | O(d) |

- **d** = number of digits in the binary number.
- Two passes: one for binary→decimal, one for decimal→octal, both O(d).

---

[⬅ Back to Index](0-index.md)
