# 117 – Factorial Using Recursion

## Problem

Find the factorial of a given non-negative integer using recursion.

**Factorial:** `n! = n × (n-1) × (n-2) × ... × 1` and `0! = 1`

**Example:**
```
Input: 5
Output: 120  (5 × 4 × 3 × 2 × 1 = 120)
```

---

## Logic

1. **Base case:** If `n == 0` or `n == 1`, return `1`.
2. **Recursive case:** Return `n * factorial(n - 1)`.

### How it works:

```
factorial(5)
= 5 * factorial(4)
= 5 * 4 * factorial(3)
= 5 * 4 * 3 * factorial(2)
= 5 * 4 * 3 * 2 * factorial(1)
= 5 * 4 * 3 * 2 * 1
= 120
```

---

## Code

### C

```c
#include <stdio.h>

int factorial(int n) {
    if (n <= 1)
        return 1;
    return n * factorial(n - 1);
}

int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);
    printf("Factorial of %d = %d\n", n, factorial(n));
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int factorial(int n) {
    if (n <= 1)
        return 1;
    return n * factorial(n - 1);
}

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;
    cout << "Factorial of " << n << " = " << factorial(n) << endl;
    return 0;
}
```

### Python

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

n = int(input("Enter a number: "))
print(f"Factorial of {n} = {factorial(n)}")
```

---

## Sample Output

```
Enter a number: 5
Factorial of 5 = 120
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n) — n recursive calls |
| Space | O(n) — recursion stack depth |
