# 051 - Check Co-Prime Numbers

## Problem

Two numbers are **Co-Prime** if their GCD (Greatest Common Divisor) is 1.

**Example:**
- `14, 15` → GCD = 1 ✅ Co-Prime
- `12, 18` → GCD = 6 ❌ Not Co-Prime

---

## Logic

1. Find GCD of the two numbers using the Euclidean Algorithm.
2. If GCD = 1 → Co-Prime.
3. Otherwise → Not Co-Prime.

---

## Code

### C

```c
#include <stdio.h>

int gcd(int a, int b) {
    while (b != 0) {
        int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}

int main() {
    int a, b;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    if (gcd(a, b) == 1)
        printf("%d and %d are Co-Prime\n", a, b);
    else
        printf("%d and %d are Not Co-Prime\n", a, b);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int gcd(int a, int b) {
    while (b != 0) {
        int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}

int main() {
    int a, b;
    cout << "Enter two numbers: ";
    cin >> a >> b;

    if (gcd(a, b) == 1)
        cout << a << " and " << b << " are Co-Prime" << endl;
    else
        cout << a << " and " << b << " are Not Co-Prime" << endl;

    return 0;
}
```

### Python

```python
def gcd(a, b):
    while b != 0:
        a, b = b, a % b
    return a

a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

if gcd(a, b) == 1:
    print(f"{a} and {b} are Co-Prime")
else:
    print(f"{a} and {b} are Not Co-Prime")
```

---

## Sample Output

```
Enter two numbers: 14 15
14 and 15 are Co-Prime

Enter two numbers: 12 18
12 and 18 are Not Co-Prime
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(log(min(a, b))) | O(1) |

---

[⬅ Back to Index](README.md)
