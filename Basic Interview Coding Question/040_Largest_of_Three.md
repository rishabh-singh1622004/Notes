# 040 - Find Largest of Three Numbers

## Problem

Find the largest among three given numbers.

**Example:**
- Input: `10 25 15`
- Output: `25`

---

## Logic

1. Compare `a` with `b` and `c`.
2. If `a >= b` and `a >= c` → `a` is largest.
3. Else if `b >= c` → `b` is largest.
4. Otherwise → `c` is largest.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int a, b, c;
    printf("Enter three numbers: ");
    scanf("%d %d %d", &a, &b, &c);

    int largest = a;
    if (b > largest) largest = b;
    if (c > largest) largest = c;

    printf("Largest = %d\n", largest);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

int main() {
    int a, b, c;
    cout << "Enter three numbers: ";
    cin >> a >> b >> c;

    int largest = max({a, b, c});
    cout << "Largest = " << largest << endl;

    return 0;
}
```

### Python

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
c = int(input("Enter third number: "))

print("Largest =", max(a, b, c))
```

---

## Sample Output

```
Enter three numbers: 10 25 15
Largest = 25
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) | O(1) |

---

[⬅ Back to Index](README.md)
