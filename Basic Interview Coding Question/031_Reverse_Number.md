# 031 - Reverse a Number

## Problem

Reverse the digits of a given number.

**Example:**
- Input: `1234`
- Output: `4321`

---

## Logic

1. Extract the last digit using `n % 10`.
2. Build the reversed number: `rev = rev * 10 + digit`.
3. Remove the last digit: `n = n / 10`.
4. Repeat until `n` becomes 0.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n, rev = 0;

    printf("Enter a number: ");
    scanf("%d", &n);

    int temp = n;
    while (temp != 0) {
        int digit = temp % 10;
        rev = rev * 10 + digit;
        temp /= 10;
    }

    printf("Reversed number: %d\n", rev);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int n, rev = 0;

    cout << "Enter a number: ";
    cin >> n;

    int temp = n;
    while (temp != 0) {
        int digit = temp % 10;
        rev = rev * 10 + digit;
        temp /= 10;
    }

    cout << "Reversed number: " << rev << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

rev = 0
temp = abs(n)

while temp != 0:
    digit = temp % 10
    rev = rev * 10 + digit
    temp //= 10

if n < 0:
    rev = -rev

print("Reversed number:", rev)
```

---

## Sample Output

```
Enter a number: 1234
Reversed number: 4321
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(d) | O(1) |

> Where d = number of digits in the number.

---

[⬅ Back to Index](README.md)
