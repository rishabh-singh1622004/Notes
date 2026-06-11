# 123 – GCD Using Recursion (Euclidean Algorithm)

## Problem

Find the Greatest Common Divisor (GCD) of two numbers using recursion (Euclidean Algorithm).

**GCD:** The largest number that divides both numbers exactly.

**Example:**
```
Input: 48, 18
Output: GCD = 6
```

---

## Logic (Euclidean Algorithm)

1. **Base case:** If `b == 0`, return `a`.
2. **Recursive case:** Return `gcd(b, a % b)`.

### How it works:

```
gcd(48, 18)
= gcd(18, 48 % 18) = gcd(18, 12)
= gcd(12, 18 % 12) = gcd(12, 6)
= gcd(6, 12 % 6)   = gcd(6, 0)
= 6  (b == 0, return a)
```

---

## Code

### C

```c
#include <stdio.h>

int gcd(int a, int b) {
    if (b == 0)
        return a;
    return gcd(b, a % b);
}

int main() {
    int a, b;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);
    printf("GCD of %d and %d = %d\n", a, b, gcd(a, b));
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int gcd(int a, int b) {
    if (b == 0)
        return a;
    return gcd(b, a % b);
}

int main() {
    int a, b;
    cout << "Enter two numbers: ";
    cin >> a >> b;
    cout << "GCD of " << a << " and " << b << " = " << gcd(a, b) << endl;
    return 0;
}
```

### Python

```python
def gcd(a, b):
    if b == 0:
        return a
    return gcd(b, a % b)

a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
print(f"GCD of {a} and {b} = {gcd(a, b)}")
```

---

## Sample Output

```
Enter two numbers: 48 18
GCD of 48 and 18 = 6
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(log(min(a, b))) — very efficient |
| Space | O(log(min(a, b))) — recursion stack depth |
