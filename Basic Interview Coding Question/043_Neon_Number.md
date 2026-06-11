# 043 - Check Neon Number

## Problem

A **Neon Number** is a number where the sum of digits of its square equals the number itself.

**Example:**
- `9` → 9² = 81 → 8 + 1 = **9** ✅
- `1` → 1² = 1 → **1** ✅
- `5` → 5² = 25 → 2 + 5 = 7 ≠ 5 ❌

---

## Logic

1. Calculate the square of the number.
2. Find the sum of digits of the square.
3. If the sum equals the original number → Neon Number.

> **Note:** Only 0, 1, and 9 are Neon Numbers.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n;

    printf("Enter a number: ");
    scanf("%d", &n);

    int square = n * n;
    int sum = 0;
    int temp = square;

    while (temp != 0) {
        sum += temp % 10;
        temp /= 10;
    }

    if (sum == n)
        printf("%d is a Neon Number\n", n);
    else
        printf("%d is Not a Neon Number\n", n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;

    cout << "Enter a number: ";
    cin >> n;

    int square = n * n;
    int sum = 0;
    int temp = square;

    while (temp != 0) {
        sum += temp % 10;
        temp /= 10;
    }

    if (sum == n)
        cout << n << " is a Neon Number" << endl;
    else
        cout << n << " is Not a Neon Number" << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

square = n * n
digit_sum = sum(int(d) for d in str(square))

if digit_sum == n:
    print(n, "is a Neon Number")
else:
    print(n, "is Not a Neon Number")
```

---

## Sample Output

```
Enter a number: 9
9 is a Neon Number

Enter a number: 5
5 is Not a Neon Number
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(d) | O(1) |

> Where d = number of digits in the square.

---

[⬅ Back to Index](README.md)
