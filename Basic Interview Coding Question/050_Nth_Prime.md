# 050 - Find Nth Prime Number

## Problem

Find the Nth prime number.

**Example:**
- Input: `5`
- Output: `11` (primes: 2, 3, 5, 7, **11**)

---

## Logic

1. Start checking from 2.
2. For each number, check if it is prime.
3. Count primes found.
4. When count reaches N, that is the answer.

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
    int n, count = 0, num = 1;

    printf("Enter N: ");
    scanf("%d", &n);

    while (count < n) {
        num++;
        if (isPrime(num))
            count++;
    }

    printf("The %dth prime number is %d\n", n, num);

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
    int n, count = 0, num = 1;

    cout << "Enter N: ";
    cin >> n;

    while (count < n) {
        num++;
        if (isPrime(num))
            count++;
    }

    cout << "The " << n << "th prime number is " << num << endl;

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

n = int(input("Enter N: "))

count = 0
num = 1

while count < n:
    num += 1
    if is_prime(num):
        count += 1

print(f"The {n}th prime number is {num}")
```

---

## Sample Output

```
Enter N: 5
The 5th prime number is 11
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n × √p) | O(1) |

> Where p is the Nth prime number.

---

[⬅ Back to Index](README.md)
