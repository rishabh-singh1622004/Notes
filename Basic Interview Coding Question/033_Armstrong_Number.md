# 033 - Check Armstrong Number

## Problem

An **Armstrong number** (narcissistic number) is a number where the sum of its digits each raised to the power of the number of digits equals the number itself.

**Example:**
- `153` → 1³ + 5³ + 3³ = 1 + 125 + 27 = **153** ✅
- `9474` → 9⁴ + 4⁴ + 7⁴ + 4⁴ = 6561 + 256 + 2401 + 256 = **9474** ✅
- `123` → 1³ + 2³ + 3³ = 1 + 8 + 27 = 36 ≠ 123 ❌

---

## Logic

1. Count the number of digits (`d`).
2. Extract each digit.
3. Calculate sum of each digit raised to the power `d`.
4. If sum equals the original number → Armstrong.

---

## Code

### C

```c
#include <stdio.h>
#include <math.h>

int main() {
    int n, temp, sum = 0, digits = 0;

    printf("Enter a number: ");
    scanf("%d", &n);

    temp = n;
    while (temp != 0) {
        digits++;
        temp /= 10;
    }

    temp = n;
    while (temp != 0) {
        int d = temp % 10;
        sum += (int)pow(d, digits);
        temp /= 10;
    }

    if (sum == n)
        printf("%d is an Armstrong number\n", n);
    else
        printf("%d is not an Armstrong number\n", n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main() {
    int n, temp, sum = 0, digits = 0;

    cout << "Enter a number: ";
    cin >> n;

    temp = n;
    while (temp != 0) {
        digits++;
        temp /= 10;
    }

    temp = n;
    while (temp != 0) {
        int d = temp % 10;
        sum += pow(d, digits);
        temp /= 10;
    }

    if (sum == n)
        cout << n << " is an Armstrong number" << endl;
    else
        cout << n << " is not an Armstrong number" << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

digits = len(str(n))
total = sum(int(d) ** digits for d in str(n))

if total == n:
    print(n, "is an Armstrong number")
else:
    print(n, "is not an Armstrong number")
```

---

## Sample Output

```
Enter a number: 153
153 is an Armstrong number

Enter a number: 123
123 is not an Armstrong number
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(d) | O(1) |

> Where d = number of digits.

---

[⬅ Back to Index](README.md)
