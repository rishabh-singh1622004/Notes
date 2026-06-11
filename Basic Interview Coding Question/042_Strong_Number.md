# 042 - Check Strong Number

## Problem

A **Strong Number** is a number where the sum of factorial of each digit equals the number itself.

**Example:**
- `145` → 1! + 4! + 5! = 1 + 24 + 120 = **145** ✅
- `40585` → 4! + 0! + 5! + 8! + 5! = 24 + 1 + 120 + 40320 + 120 = **40585** ✅
- `123` → 1! + 2! + 3! = 1 + 2 + 6 = 9 ≠ 123 ❌

---

## Logic

1. Extract each digit.
2. Find factorial of each digit.
3. Sum all the factorials.
4. If sum equals the original number → Strong Number.

---

## Code

### C

```c
#include <stdio.h>

int factorial(int n) {
    int fact = 1;
    for (int i = 1; i <= n; i++)
        fact *= i;
    return fact;
}

int main() {
    int n, sum = 0;

    printf("Enter a number: ");
    scanf("%d", &n);

    int temp = n;
    while (temp != 0) {
        sum += factorial(temp % 10);
        temp /= 10;
    }

    if (sum == n)
        printf("%d is a Strong Number\n", n);
    else
        printf("%d is Not a Strong Number\n", n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int factorial(int n) {
    int fact = 1;
    for (int i = 1; i <= n; i++)
        fact *= i;
    return fact;
}

int main() {
    int n, sum = 0;

    cout << "Enter a number: ";
    cin >> n;

    int temp = n;
    while (temp != 0) {
        sum += factorial(temp % 10);
        temp /= 10;
    }

    if (sum == n)
        cout << n << " is a Strong Number" << endl;
    else
        cout << n << " is Not a Strong Number" << endl;

    return 0;
}
```

### Python

```python
import math

n = int(input("Enter a number: "))

digit_fact_sum = sum(math.factorial(int(d)) for d in str(n))

if digit_fact_sum == n:
    print(n, "is a Strong Number")
else:
    print(n, "is Not a Strong Number")
```

---

## Sample Output

```
Enter a number: 145
145 is a Strong Number

Enter a number: 123
123 is Not a Strong Number
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(d) | O(1) |

> Where d = number of digits. Factorial of a single digit (0-9) is constant time.

---

[⬅ Back to Index](README.md)
