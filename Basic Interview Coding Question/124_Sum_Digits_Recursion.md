# 124 – Sum of Digits Using Recursion

## Problem

Find the sum of digits of a given number using recursion.

**Example:**
```
Input: 1234
Output: 10  (1 + 2 + 3 + 4 = 10)
```

---

## Logic

1. **Base case:** If `n == 0`, return `0`.
2. **Recursive case:** Return `(n % 10) + sumDigits(n / 10)`.
   - `n % 10` gives the last digit.
   - `n / 10` removes the last digit.

### How it works:

```
sumDigits(1234)
= 4 + sumDigits(123)
= 4 + 3 + sumDigits(12)
= 4 + 3 + 2 + sumDigits(1)
= 4 + 3 + 2 + 1 + sumDigits(0)
= 4 + 3 + 2 + 1 + 0
= 10
```

---

## Code

### C

```c
#include <stdio.h>

int sumDigits(int n) {
    if (n == 0)
        return 0;
    return (n % 10) + sumDigits(n / 10);
}

int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);
    printf("Sum of digits of %d = %d\n", n, sumDigits(n));
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int sumDigits(int n) {
    if (n == 0)
        return 0;
    return (n % 10) + sumDigits(n / 10);
}

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;
    cout << "Sum of digits of " << n << " = " << sumDigits(n) << endl;
    return 0;
}
```

### Python

```python
def sum_digits(n):
    if n == 0:
        return 0
    return (n % 10) + sum_digits(n // 10)

n = int(input("Enter a number: "))
print(f"Sum of digits of {n} = {sum_digits(n)}")
```

---

## Sample Output

```
Enter a number: 1234
Sum of digits of 1234 = 10
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(d) — where d is the number of digits (i.e., O(log n)) |
| Space | O(d) — recursion stack depth |
