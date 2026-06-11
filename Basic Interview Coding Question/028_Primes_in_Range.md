# 028 - Print All Prime Numbers in a Range

## Problem

Print all prime numbers between two given numbers (inclusive).

**Example:**
- Input: `10 30`
- Output: `11 13 17 19 23 29`

---

## Logic

1. Take start and end of range as input.
2. For each number in the range, check if it is prime.
3. If prime, print it.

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
    int start, end;
    printf("Enter range (start end): ");
    scanf("%d %d", &start, &end);

    printf("Prime numbers from %d to %d: ", start, end);
    for (int i = start; i <= end; i++) {
        if (isPrime(i))
            printf("%d ", i);
    }
    printf("\n");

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
    int start, end;
    cout << "Enter range (start end): ";
    cin >> start >> end;

    cout << "Prime numbers from " << start << " to " << end << ": ";
    for (int i = start; i <= end; i++) {
        if (isPrime(i))
            cout << i << " ";
    }
    cout << endl;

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

start = int(input("Enter start: "))
end = int(input("Enter end: "))

primes = [i for i in range(start, end + 1) if is_prime(i)]
print("Prime numbers:", ' '.join(map(str, primes)))
```

---

## Sample Output

```
Enter range (start end): 10 30
Prime numbers from 10 to 30: 11 13 17 19 23 29
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n × √n) | O(1) |

> Where n = number of elements in the range.

---

[⬅ Back to Index](README.md)
