# 046 - Check Abundant Number

## Problem

An **Abundant Number** is a number where the sum of its proper divisors (excluding itself) is greater than the number.

**Example:**
- `12` → Divisors: 1, 2, 3, 4, 6 → Sum = 16 > 12 ✅ Abundant
- `18` → Divisors: 1, 2, 3, 6, 9 → Sum = 21 > 18 ✅ Abundant
- `15` → Divisors: 1, 3, 5 → Sum = 9 < 15 ❌ Not Abundant

---

## Logic

1. Find all proper divisors of `n` (from 1 to n/2).
2. Calculate their sum.
3. If sum > n → Abundant Number.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n, sum = 0;

    printf("Enter a number: ");
    scanf("%d", &n);

    for (int i = 1; i <= n / 2; i++) {
        if (n % i == 0)
            sum += i;
    }

    if (sum > n)
        printf("%d is an Abundant Number (sum = %d)\n", n, sum);
    else
        printf("%d is Not an Abundant Number (sum = %d)\n", n, sum);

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

    for (int i = 1; i <= n / 2; i++) {
        if (n % i == 0)
            sum += i;
    }

    if (sum > n)
        cout << n << " is an Abundant Number (sum = " << sum << ")" << endl;
    else
        cout << n << " is Not an Abundant Number (sum = " << sum << ")" << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

total = sum(i for i in range(1, n // 2 + 1) if n % i == 0)

if total > n:
    print(f"{n} is an Abundant Number (sum = {total})")
else:
    print(f"{n} is Not an Abundant Number (sum = {total})")
```

---

## Sample Output

```
Enter a number: 12
12 is an Abundant Number (sum = 16)

Enter a number: 15
15 is Not an Abundant Number (sum = 9)
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
