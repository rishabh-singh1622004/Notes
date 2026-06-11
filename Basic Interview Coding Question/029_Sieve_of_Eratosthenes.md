# 029 - Sieve of Eratosthenes

## Problem

Find all prime numbers up to a given number `n` using the Sieve of Eratosthenes algorithm.

**Example:**
- Input: `30`
- Output: `2 3 5 7 11 13 17 19 23 29`

---

## Logic

1. Create a boolean array of size `n+1`, mark all entries as `true`.
2. Start from 2 (smallest prime).
3. For each number `i` that is still `true`, mark all its multiples as `false`.
4. Repeat for all numbers up to √n.
5. Numbers still marked `true` are prime.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>
#include <math.h>

void sieve(int n) {
    int isPrime[n + 1];
    memset(isPrime, 1, sizeof(isPrime));

    isPrime[0] = isPrime[1] = 0;

    for (int i = 2; i <= sqrt(n); i++) {
        if (isPrime[i]) {
            for (int j = i * i; j <= n; j += i) {
                isPrime[j] = 0;
            }
        }
    }

    printf("Primes up to %d: ", n);
    for (int i = 2; i <= n; i++) {
        if (isPrime[i])
            printf("%d ", i);
    }
    printf("\n");
}

int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);

    sieve(n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <vector>
#include <cmath>
using namespace std;

void sieve(int n) {
    vector<bool> isPrime(n + 1, true);
    isPrime[0] = isPrime[1] = false;

    for (int i = 2; i <= sqrt(n); i++) {
        if (isPrime[i]) {
            for (int j = i * i; j <= n; j += i) {
                isPrime[j] = false;
            }
        }
    }

    cout << "Primes up to " << n << ": ";
    for (int i = 2; i <= n; i++) {
        if (isPrime[i])
            cout << i << " ";
    }
    cout << endl;
}

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;

    sieve(n);

    return 0;
}
```

### Python

```python
import math

def sieve(n):
    is_prime = [True] * (n + 1)
    is_prime[0] = is_prime[1] = False

    for i in range(2, int(math.sqrt(n)) + 1):
        if is_prime[i]:
            for j in range(i * i, n + 1, i):
                is_prime[j] = False

    primes = [i for i in range(2, n + 1) if is_prime[i]]
    return primes

n = int(input("Enter a number: "))
print("Primes up to", n, ":", ' '.join(map(str, sieve(n))))
```

---

## Sample Output

```
Enter a number: 30
Primes up to 30: 2 3 5 7 11 13 17 19 23 29
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n log log n) | O(n) |

> Much faster than checking each number individually for large ranges.

---

[⬅ Back to Index](README.md)
