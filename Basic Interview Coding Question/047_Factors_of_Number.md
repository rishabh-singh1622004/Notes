# 047 - Find All Factors of a Number

## Problem

Find and print all the factors (divisors) of a given number.

**Example:**
- Input: `24`
- Output: `1 2 3 4 6 8 12 24`

---

## Logic

1. Loop from 1 to `n`.
2. If `n % i == 0` → `i` is a factor.
3. **Optimized:** Loop from 1 to √n and print both `i` and `n/i`.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n;

    printf("Enter a number: ");
    scanf("%d", &n);

    printf("Factors of %d: ", n);
    for (int i = 1; i <= n; i++) {
        if (n % i == 0)
            printf("%d ", i);
    }
    printf("\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;

    cout << "Enter a number: ";
    cin >> n;

    cout << "Factors of " << n << ": ";
    for (int i = 1; i <= n; i++) {
        if (n % i == 0)
            cout << i << " ";
    }
    cout << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

factors = [i for i in range(1, n + 1) if n % i == 0]
print("Factors of", n, ":", ' '.join(map(str, factors)))
```

---

## Sample Output

```
Enter a number: 24
Factors of 24: 1 2 3 4 6 8 12 24
```

---

## Complexity

| Method | Time | Space |
|--------|------|-------|
| Simple | O(n) | O(1) |
| Optimized (√n) | O(√n) | O(1) |

---

[⬅ Back to Index](README.md)
