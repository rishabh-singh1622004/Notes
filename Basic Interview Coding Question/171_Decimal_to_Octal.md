# 171 - Decimal to Octal

## Problem

Convert a given decimal (base 10) number to its octal (base 8) representation.

**Example:**
- Input: `65`
- Output: `101`

---

## Logic

1. Repeatedly divide the number by 8.
2. Store each remainder.
3. The octal number is the remainders read in **reverse** order.

### How it works (visual):

```
65 ÷ 8 = 8  remainder 1
 8 ÷ 8 = 1  remainder 0
 1 ÷ 8 = 0  remainder 1

Read remainders bottom to top → 101
```

---

## Code

### C

```c
#include <stdio.h>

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
    int num = 65;
    printf("Octal of %d: ", num);
    decimalToOctal(num);
    printf("\n");
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

void decimalToOctal(int n) {
    if (n == 0) {
        cout << 0;
        return;
    }

    int octal[32], i = 0;

    while (n > 0) {
        octal[i++] = n % 8;
        n /= 8;
    }

    for (int j = i - 1; j >= 0; j--)
        cout << octal[j];
}

int main() {
    int num = 65;
    cout << "Octal of " << num << ": ";
    decimalToOctal(num);
    cout << endl;
    return 0;
}
```

### Python

```python
def decimal_to_octal(n):
    if n == 0:
        return "0"
    result = ""
    while n > 0:
        result = str(n % 8) + result
        n //= 8
    return result

num = 65
print(f"Octal of {num}: {decimal_to_octal(num)}")

# Built-in: oct(65) → '0o101'
```

---

## Sample Output

```
Octal of 65: 101
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| | O(log₈ n) | O(log₈ n) |

- Each division by 8 reduces the number, so the loop runs **log₈(n)** times.
- Space is used to store the octal digits.

---

[⬅ Back to Index](0-index.md)
