# 120 – Power of a Number Using Recursion

## Problem

Calculate `base^exponent` (base raised to the power exponent) using recursion.

**Example:**
```
Input: base = 2, exponent = 5
Output: 32  (2 × 2 × 2 × 2 × 2 = 32)
```

---

## Logic

1. **Base case:** If `exp == 0`, return `1`.
2. **Recursive case:** Return `base * power(base, exp - 1)`.

### How it works:

```
power(2, 5)
= 2 * power(2, 4)
= 2 * 2 * power(2, 3)
= 2 * 2 * 2 * power(2, 2)
= 2 * 2 * 2 * 2 * power(2, 1)
= 2 * 2 * 2 * 2 * 2 * power(2, 0)
= 2 * 2 * 2 * 2 * 2 * 1
= 32
```

---

## Code

### C

```c
#include <stdio.h>

int power(int base, int exp) {
    if (exp == 0)
        return 1;
    return base * power(base, exp - 1);
}

int main() {
    int base, exp;
    printf("Enter base and exponent: ");
    scanf("%d %d", &base, &exp);
    printf("%d ^ %d = %d\n", base, exp, power(base, exp));
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int power(int base, int exp) {
    if (exp == 0)
        return 1;
    return base * power(base, exp - 1);
}

int main() {
    int base, exp;
    cout << "Enter base and exponent: ";
    cin >> base >> exp;
    cout << base << " ^ " << exp << " = " << power(base, exp) << endl;
    return 0;
}
```

### Python

```python
def power(base, exp):
    if exp == 0:
        return 1
    return base * power(base, exp - 1)

base = int(input("Enter base: "))
exp = int(input("Enter exponent: "))
print(f"{base} ^ {exp} = {power(base, exp)}")
```

---

## Sample Output

```
Enter base and exponent: 2 5
2 ^ 5 = 32
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n) — where n is the exponent |
| Space | O(n) — recursion stack depth |

> **Optimized:** Use **exponentiation by squaring** for O(log n) time — if exp is even: `power(base*base, exp/2)`, if odd: `base * power(base, exp-1)`.
