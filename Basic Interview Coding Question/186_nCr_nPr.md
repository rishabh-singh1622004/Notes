# 186 - Find nCr and nPr

## Problem

Given `n` and `r`, find:
- **nPr** (Permutation): Number of ways to arrange `r` items from `n` items.
- **nCr** (Combination): Number of ways to choose `r` items from `n` items.

**Formulas:**
- `nPr = n! / (n - r)!`
- `nCr = n! / (r! × (n - r)!)`

**Example:**
- Input: `n = 5, r = 3`
- Output: `nPr = 60, nCr = 10`

---

## Logic

1. Calculate factorial of `n`, `r`, and `(n - r)`.
2. Apply the formulas for nPr and nCr.

---

## Code

### C

```c
#include <stdio.h>

long long factorial(int num) {
    long long result = 1;
    for (int i = 2; i <= num; i++)
        result *= i;
    return result;
}

int main() {
    int n, r;
    printf("Enter n and r: ");
    scanf("%d %d", &n, &r);

    if (r > n) {
        printf("Error: r cannot be greater than n\n");
        return 1;
    }

    long long nPr = factorial(n) / factorial(n - r);
    long long nCr = factorial(n) / (factorial(r) * factorial(n - r));

    printf("nPr = %lld\n", nPr);
    printf("nCr = %lld\n", nCr);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

long long factorial(int num) {
    long long result = 1;
    for (int i = 2; i <= num; i++)
        result *= i;
    return result;
}

int main() {
    int n, r;
    cout << "Enter n and r: ";
    cin >> n >> r;

    if (r > n) {
        cout << "Error: r cannot be greater than n" << endl;
        return 1;
    }

    long long nPr = factorial(n) / factorial(n - r);
    long long nCr = factorial(n) / (factorial(r) * factorial(n - r));

    cout << "nPr = " << nPr << endl;
    cout << "nCr = " << nCr << endl;

    return 0;
}
```

### Python

```python
import math

n = int(input("Enter n: "))
r = int(input("Enter r: "))

if r > n:
    print("Error: r cannot be greater than n")
else:
    nPr = math.factorial(n) // math.factorial(n - r)
    nCr = math.factorial(n) // (math.factorial(r) * math.factorial(n - r))

    print(f"nPr = {nPr}")
    print(f"nCr = {nCr}")
```

---

## Sample Output

```
Enter n and r: 5 3
nPr = 60
nCr = 10
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

- Factorial computation takes O(n) time.

---

[⬅ Back to Index](0-index.md)
