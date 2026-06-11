# 026 - Find Factorial of a Number

## Problem

Find the factorial of a given number `n`.  
Factorial of n = `n! = n × (n-1) × (n-2) × ... × 1`

**Example:**
- Input: `5`
- Output: `120` (5 × 4 × 3 × 2 × 1 = 120)

---

## Logic

1. Initialize `result = 1`.
2. Multiply `result` by every number from 1 to n.
3. `0! = 1` and `1! = 1` (base cases).

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n;
    long long fact = 1;

    printf("Enter a number: ");
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        fact *= i;
    }

    printf("Factorial of %d = %lld\n", n, fact);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    long long fact = 1;

    cout << "Enter a number: ";
    cin >> n;

    for (int i = 1; i <= n; i++) {
        fact *= i;
    }

    cout << "Factorial of " << n << " = " << fact << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

fact = 1
for i in range(1, n + 1):
    fact *= i

print(f"Factorial of {n} = {fact}")
```

---

## Sample Output

```
Enter a number: 5
Factorial of 5 = 120
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
