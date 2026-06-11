# 182 - Find the Sum of a GP Series

## Problem

Given the first term `a`, common ratio `r`, and number of terms `n`, find the sum of the Geometric Progression (GP) series.

**Formula:**
- Nth term: `a * r^(n-1)`
- Sum (r ≠ 1): `a * (r^n - 1) / (r - 1)`
- Sum (r = 1): `a * n`

**Example:**
- Input: `a = 2, r = 3, n = 4`
- Series: `2, 6, 18, 54`
- Output: `Sum = 80`

---

## Logic

1. If `r == 1`, sum is simply `a * n`.
2. Otherwise, use the formula: `a * (r^n - 1) / (r - 1)`.
3. Optionally, print each term of the series.

---

## Code

### C

```c
#include <stdio.h>
#include <math.h>

int main() {
    double a, r;
    int n;

    printf("Enter first term (a): ");
    scanf("%lf", &a);
    printf("Enter common ratio (r): ");
    scanf("%lf", &r);
    printf("Enter number of terms (n): ");
    scanf("%d", &n);

    printf("GP Series: ");
    double term = a;
    for (int i = 0; i < n; i++) {
        printf("%.0f ", term);
        term *= r;
    }

    double sum;
    if (r == 1)
        sum = a * n;
    else
        sum = a * (pow(r, n) - 1) / (r - 1);

    printf("\nSum of GP = %.2f\n", sum);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main() {
    double a, r;
    int n;

    cout << "Enter first term (a): ";
    cin >> a;
    cout << "Enter common ratio (r): ";
    cin >> r;
    cout << "Enter number of terms (n): ";
    cin >> n;

    cout << "GP Series: ";
    double term = a;
    for (int i = 0; i < n; i++) {
        cout << term << " ";
        term *= r;
    }

    double sum;
    if (r == 1)
        sum = a * n;
    else
        sum = a * (pow(r, n) - 1) / (r - 1);

    cout << "\nSum of GP = " << sum << endl;

    return 0;
}
```

### Python

```python
a = float(input("Enter first term (a): "))
r = float(input("Enter common ratio (r): "))
n = int(input("Enter number of terms (n): "))

series = [a * r**i for i in range(n)]
print("GP Series:", *[int(x) if x == int(x) else x for x in series])

if r == 1:
    total = a * n
else:
    total = a * (r**n - 1) / (r - 1)

print(f"Sum of GP = {total}")
```

---

## Sample Output

```
Enter first term (a): 2
Enter common ratio (r): 3
Enter number of terms (n): 4
GP Series: 2 6 18 54
Sum of GP = 80.00
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| Formula only | O(1) | O(1) |
| With printing series | O(n) | O(1) |

> `pow(r, n)` is O(log n) internally but treated as O(1) for practical purposes.

---

[⬅ Back to Index](0-index.md)
