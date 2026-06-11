# 039 - Check Perfect Number

## Problem

A **Perfect Number** is a number whose sum of proper divisors (excluding itself) equals the number.

**Example:**
- `6` → Divisors: 1, 2, 3 → Sum = 6 ✅ Perfect
- `28` → Divisors: 1, 2, 4, 7, 14 → Sum = 28 ✅ Perfect
- `12` → Divisors: 1, 2, 3, 4, 6 → Sum = 16 ❌ Not Perfect

---

## Logic

1. Find all divisors of `n` from 1 to `n/2`.
2. Add them up.
3. If sum equals `n` → Perfect Number.

---

## Code

### C

```c
#include <stdio.h>

int isPerfect(int n) {
    int sum = 0;
    for (int i = 1; i <= n / 2; i++) {
        if (n % i == 0)
            sum += i;
    }
    return sum == n;
}

int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);

    if (isPerfect(n))
        printf("%d is a Perfect Number\n", n);
    else
        printf("%d is Not a Perfect Number\n", n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

bool isPerfect(int n) {
    int sum = 0;
    for (int i = 1; i <= n / 2; i++) {
        if (n % i == 0)
            sum += i;
    }
    return sum == n;
}

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;

    if (isPerfect(n))
        cout << n << " is a Perfect Number" << endl;
    else
        cout << n << " is Not a Perfect Number" << endl;

    return 0;
}
```

### Python

```python
def is_perfect(n):
    total = sum(i for i in range(1, n // 2 + 1) if n % i == 0)
    return total == n

n = int(input("Enter a number: "))

if is_perfect(n):
    print(n, "is a Perfect Number")
else:
    print(n, "is Not a Perfect Number")
```

---

## Sample Output

```
Enter a number: 28
28 is a Perfect Number

Enter a number: 12
12 is Not a Perfect Number
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

> Can be optimized to O(√n) by using the pair-divisor trick.

---

[⬅ Back to Index](README.md)
