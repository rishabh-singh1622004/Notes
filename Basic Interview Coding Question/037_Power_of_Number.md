# 037 - Power of a Number

## Problem

Calculate `base` raised to the power `exponent` (base^exp).

**Example:**
- Input: `base = 2, exp = 10`
- Output: `1024`

---

## Logic

### Simple Method
Multiply `base` by itself `exp` times.

### Efficient Method (Exponentiation by Squaring)
- If exp is even: `power(base, exp) = power(base * base, exp / 2)`
- If exp is odd: `result = base * power(base, exp - 1)`

---

## Code

### C

```c
#include <stdio.h>

long long power(int base, int exp) {
    long long result = 1;
    for (int i = 0; i < exp; i++) {
        result *= base;
    }
    return result;
}

int main() {
    int base, exp;
    printf("Enter base and exponent: ");
    scanf("%d %d", &base, &exp);

    printf("%d ^ %d = %lld\n", base, exp, power(base, exp));

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

long long power(int base, int exp) {
    long long result = 1;
    for (int i = 0; i < exp; i++) {
        result *= base;
    }
    return result;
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
base = int(input("Enter base: "))
exp = int(input("Enter exponent: "))

result = base ** exp

print(f"{base} ^ {exp} = {result}")
```

---

## Sample Output

```
Enter base and exponent: 2 10
2 ^ 10 = 1024
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| Simple Loop | O(exp) | O(1) |
| Exponentiation by Squaring | O(log exp) | O(1) |

---

[⬅ Back to Index](README.md)
