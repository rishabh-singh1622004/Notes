# 044 - Check Harshad (Niven) Number

## Problem

A **Harshad Number** (or Niven Number) is a number that is divisible by the sum of its digits.

**Example:**
- `18` → 1 + 8 = 9 → 18 / 9 = 2 (divisible) ✅
- `21` → 2 + 1 = 3 → 21 / 3 = 7 (divisible) ✅
- `14` → 1 + 4 = 5 → 14 / 5 = 2.8 (not divisible) ❌

---

## Logic

1. Find the sum of digits of the number.
2. If the number is divisible by this sum → Harshad Number.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n, sum = 0;

    printf("Enter a number: ");
    scanf("%d", &n);

    int temp = n;
    while (temp != 0) {
        sum += temp % 10;
        temp /= 10;
    }

    if (n % sum == 0)
        printf("%d is a Harshad Number\n", n);
    else
        printf("%d is Not a Harshad Number\n", n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int n, sum = 0;

    cout << "Enter a number: ";
    cin >> n;

    int temp = n;
    while (temp != 0) {
        sum += temp % 10;
        temp /= 10;
    }

    if (n % sum == 0)
        cout << n << " is a Harshad Number" << endl;
    else
        cout << n << " is Not a Harshad Number" << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

digit_sum = sum(int(d) for d in str(n))

if n % digit_sum == 0:
    print(n, "is a Harshad Number")
else:
    print(n, "is Not a Harshad Number")
```

---

## Sample Output

```
Enter a number: 18
18 is a Harshad Number

Enter a number: 14
14 is Not a Harshad Number
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(d) | O(1) |

> Where d = number of digits.

---

[⬅ Back to Index](README.md)
