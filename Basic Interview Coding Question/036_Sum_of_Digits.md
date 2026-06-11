# 036 - Sum of Digits of a Number

## Problem

Find the sum of all digits of a given number.

**Example:**
- Input: `1234`
- Output: `10` (1 + 2 + 3 + 4)

---

## Logic

1. Extract the last digit: `digit = n % 10`.
2. Add it to sum.
3. Remove the last digit: `n = n / 10`.
4. Repeat until `n` becomes 0.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n, sum = 0;

    printf("Enter a number: ");
    scanf("%d", &n);

    int temp = n;
    while (temp != 0) {
        sum += temp % 10;
        temp /= 10;
    }

    printf("Sum of digits of %d = %d\n", n, sum);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int n, sum = 0;

    cout << "Enter a number: ";
    cin >> n;

    int temp = n;
    while (temp != 0) {
        sum += temp % 10;
        temp /= 10;
    }

    cout << "Sum of digits of " << n << " = " << sum << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

digit_sum = sum(int(d) for d in str(n))

print(f"Sum of digits of {n} = {digit_sum}")
```

---

## Sample Output

```
Enter a number: 1234
Sum of digits of 1234 = 10
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(d) | O(1) |

> Where d = number of digits.

---

[⬅ Back to Index](README.md)
