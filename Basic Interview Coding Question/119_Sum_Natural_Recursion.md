# 119 – Sum of Natural Numbers Using Recursion

## Problem

Find the sum of the first `n` natural numbers using recursion.

**Formula:** `1 + 2 + 3 + ... + n`

**Example:**
```
Input: 5
Output: 15  (1 + 2 + 3 + 4 + 5 = 15)
```

---

## Logic

1. **Base case:** If `n == 0`, return `0`.
2. **Recursive case:** Return `n + sum(n - 1)`.

### How it works:

```
sum(5)
= 5 + sum(4)
= 5 + 4 + sum(3)
= 5 + 4 + 3 + sum(2)
= 5 + 4 + 3 + 2 + sum(1)
= 5 + 4 + 3 + 2 + 1 + sum(0)
= 5 + 4 + 3 + 2 + 1 + 0
= 15
```

---

## Code

### C

```c
#include <stdio.h>

int sumN(int n) {
    if (n == 0)
        return 0;
    return n + sumN(n - 1);
}

int main() {
    int n;
    printf("Enter n: ");
    scanf("%d", &n);
    printf("Sum of first %d natural numbers = %d\n", n, sumN(n));
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int sumN(int n) {
    if (n == 0)
        return 0;
    return n + sumN(n - 1);
}

int main() {
    int n;
    cout << "Enter n: ";
    cin >> n;
    cout << "Sum of first " << n << " natural numbers = " << sumN(n) << endl;
    return 0;
}
```

### Python

```python
def sum_n(n):
    if n == 0:
        return 0
    return n + sum_n(n - 1)

n = int(input("Enter n: "))
print(f"Sum of first {n} natural numbers = {sum_n(n)}")
```

---

## Sample Output

```
Enter n: 5
Sum of first 5 natural numbers = 15
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n) — n recursive calls |
| Space | O(n) — recursion stack depth |

> **Note:** The direct formula `n * (n + 1) / 2` gives O(1) time, but this problem demonstrates recursion.
