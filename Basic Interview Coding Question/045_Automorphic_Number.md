# 045 - Check Automorphic Number

## Problem

An **Automorphic Number** is a number whose square ends with the number itself.

**Example:**
- `5` → 5² = 2**5** ✅
- `6` → 6² = 3**6** ✅
- `25` → 25² = 6**25** ✅
- `76` → 76² = 57**76** ✅
- `7` → 7² = 49 (does not end with 7) ❌

---

## Logic

1. Calculate the square of the number.
2. Check if the square ends with the original number.
3. Use modulus: `square % (10^digits) == n`.

---

## Code

### C

```c
#include <stdio.h>
#include <math.h>

int main() {
    int n;

    printf("Enter a number: ");
    scanf("%d", &n);

    int square = n * n;

    // Count digits in n
    int digits = 0;
    int temp = n;
    while (temp != 0) {
        digits++;
        temp /= 10;
    }

    int divisor = (int)pow(10, digits);

    if (square % divisor == n)
        printf("%d is an Automorphic Number\n", n);
    else
        printf("%d is Not an Automorphic Number\n", n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main() {
    int n;

    cout << "Enter a number: ";
    cin >> n;

    int square = n * n;

    int digits = 0;
    int temp = n;
    while (temp != 0) {
        digits++;
        temp /= 10;
    }

    int divisor = pow(10, digits);

    if (square % divisor == n)
        cout << n << " is an Automorphic Number" << endl;
    else
        cout << n << " is Not an Automorphic Number" << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

square = n * n

if str(square).endswith(str(n)):
    print(n, "is an Automorphic Number")
else:
    print(n, "is Not an Automorphic Number")
```

---

## Sample Output

```
Enter a number: 25
25 is an Automorphic Number

Enter a number: 7
7 is Not an Automorphic Number
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(d) | O(1) |

> Where d = number of digits.

---

[⬅ Back to Index](README.md)
