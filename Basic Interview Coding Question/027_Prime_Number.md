# 027 - Check Prime Number

## Problem

Check whether a given number is prime or not.  
A **prime number** is a number greater than 1 that has no divisors other than 1 and itself.

**Example:**
- Input: `7` → Output: `Prime`
- Input: `10` → Output: `Not Prime`

---

## Logic

1. If `n <= 1` → Not Prime.
2. If `n <= 3` → Prime.
3. If `n` is divisible by 2 or 3 → Not Prime.
4. Check divisibility from 5 to √n (only odd numbers). If any divides `n` → Not Prime.
5. Otherwise → Prime.

> **Why √n?** If `n` has a factor larger than √n, then it must also have a factor smaller than √n.

---

## Code

### C

```c
#include <stdio.h>
#include <math.h>

int isPrime(int n) {
    if (n <= 1) return 0;
    if (n <= 3) return 1;
    if (n % 2 == 0 || n % 3 == 0) return 0;

    for (int i = 5; i <= sqrt(n); i += 2) {
        if (n % i == 0)
            return 0;
    }
    return 1;
}

int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);

    if (isPrime(n))
        printf("%d is Prime\n", n);
    else
        printf("%d is Not Prime\n", n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <cmath>
using namespace std;

bool isPrime(int n) {
    if (n <= 1) return false;
    if (n <= 3) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;

    for (int i = 5; i <= sqrt(n); i += 2) {
        if (n % i == 0)
            return false;
    }
    return true;
}

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;

    if (isPrime(n))
        cout << n << " is Prime" << endl;
    else
        cout << n << " is Not Prime" << endl;

    return 0;
}
```

### Python

```python
import math

def is_prime(n):
    if n <= 1:
        return False
    if n <= 3:
        return True
    if n % 2 == 0 or n % 3 == 0:
        return False

    for i in range(5, int(math.sqrt(n)) + 1, 2):
        if n % i == 0:
            return False
    return True

n = int(input("Enter a number: "))

if is_prime(n):
    print(n, "is Prime")
else:
    print(n, "is Not Prime")
```

---

## Sample Output

```
Enter a number: 7
7 is Prime

Enter a number: 10
10 is Not Prime
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(√n) | O(1) |

---

[⬅ Back to Index](README.md)
