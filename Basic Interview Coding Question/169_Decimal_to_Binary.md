# 169 - Decimal to Binary

## Problem

Convert a given decimal (base 10) number to its binary (base 2) representation.

**Example:**
- Input: `13`
- Output: `1101`

---

## Logic

1. Repeatedly divide the number by 2.
2. Store each remainder.
3. The binary number is the remainders read in **reverse** order.

### How it works (visual):

```
13 ÷ 2 = 6  remainder 1
 6 ÷ 2 = 3  remainder 0
 3 ÷ 2 = 1  remainder 1
 1 ÷ 2 = 0  remainder 1

Read remainders bottom to top → 1101
```

---

## Code

### C

```c
#include <stdio.h>

void decimalToBinary(int n) {
    int binary[32], i = 0;

    if (n == 0) {
        printf("0");
        return;
    }

    while (n > 0) {
        binary[i++] = n % 2;
        n /= 2;
    }

    for (int j = i - 1; j >= 0; j--)
        printf("%d", binary[j]);
}

int main() {
    int num = 13;
    printf("Binary of %d: ", num);
    decimalToBinary(num);
    printf("\n");
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

void decimalToBinary(int n) {
    if (n == 0) {
        cout << 0;
        return;
    }

    int binary[32], i = 0;

    while (n > 0) {
        binary[i++] = n % 2;
        n /= 2;
    }

    for (int j = i - 1; j >= 0; j--)
        cout << binary[j];
}

int main() {
    int num = 13;
    cout << "Binary of " << num << ": ";
    decimalToBinary(num);
    cout << endl;
    return 0;
}
```

### Python

```python
def decimal_to_binary(n):
    if n == 0:
        return "0"
    result = ""
    while n > 0:
        result = str(n % 2) + result
        n //= 2
    return result

num = 13
print(f"Binary of {num}: {decimal_to_binary(num)}")

# Built-in: bin(13) → '0b1101'
```

---

## Sample Output

```
Binary of 13: 1101
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| | O(log n) | O(log n) |

- Each division by 2 reduces the number, so the loop runs **log₂(n)** times.
- Space is used to store the binary digits.

---

[⬅ Back to Index](0-index.md)
