# 173 - Decimal to Hexadecimal

## Problem

Convert a given decimal (base 10) number to its hexadecimal (base 16) representation.

**Example:**
- Input: `255`
- Output: `FF`

---

## Logic

1. Repeatedly divide the number by 16.
2. Store each remainder.
3. Map remainders 10–15 to letters A–F.
4. The hex number is the remainders read in **reverse** order.

### How it works (visual):

```
255 ÷ 16 = 15  remainder 15 → F
 15 ÷ 16 = 0   remainder 15 → F

Read remainders bottom to top → FF
```

### Remainder to Hex Mapping:

```
0–9   → '0'–'9'
10    → 'A'
11    → 'B'
12    → 'C'
13    → 'D'
14    → 'E'
15    → 'F'
```

---

## Code

### C

```c
#include <stdio.h>

void decimalToHex(int n) {
    char hex[32];
    int i = 0;

    if (n == 0) {
        printf("0");
        return;
    }

    while (n > 0) {
        int rem = n % 16;
        if (rem < 10)
            hex[i++] = rem + '0';
        else
            hex[i++] = (rem - 10) + 'A';
        n /= 16;
    }

    for (int j = i - 1; j >= 0; j--)
        printf("%c", hex[j]);
}

int main() {
    int num = 255;
    printf("Hexadecimal of %d: ", num);
    decimalToHex(num);
    printf("\n");
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

string decimalToHex(int n) {
    if (n == 0) return "0";

    string hex = "";
    char digits[] = "0123456789ABCDEF";

    while (n > 0) {
        hex = digits[n % 16] + hex;
        n /= 16;
    }

    return hex;
}

int main() {
    int num = 255;
    cout << "Hexadecimal of " << num << ": " << decimalToHex(num) << endl;
    return 0;
}
```

### Python

```python
def decimal_to_hex(n):
    if n == 0:
        return "0"
    digits = "0123456789ABCDEF"
    result = ""
    while n > 0:
        result = digits[n % 16] + result
        n //= 16
    return result

num = 255
print(f"Hexadecimal of {num}: {decimal_to_hex(num)}")

# Built-in: hex(255) → '0xff'
```

---

## Sample Output

```
Hexadecimal of 255: FF
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| | O(log₁₆ n) | O(log₁₆ n) |

- Each division by 16 reduces the number, so the loop runs **log₁₆(n)** times.
- Space is used to store the hex digits.

---

[⬅ Back to Index](0-index.md)
