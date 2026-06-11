# 038 - Count Number of Digits

## Problem

Count how many digits are in a given number.

**Example:**
- Input: `12345`
- Output: `5`

---

## Logic

1. Keep dividing the number by 10.
2. Increment a counter each time.
3. Stop when the number becomes 0.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n, count = 0;

    printf("Enter a number: ");
    scanf("%d", &n);

    int temp = n;
    if (temp == 0)
        count = 1;

    while (temp != 0) {
        count++;
        temp /= 10;
    }

    printf("Number of digits in %d = %d\n", n, count);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int n, count = 0;

    cout << "Enter a number: ";
    cin >> n;

    int temp = n;
    if (temp == 0)
        count = 1;

    while (temp != 0) {
        count++;
        temp /= 10;
    }

    cout << "Number of digits in " << n << " = " << count << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

count = len(str(abs(n)))

print(f"Number of digits in {n} = {count}")
```

---

## Sample Output

```
Enter a number: 12345
Number of digits in 12345 = 5
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(d) | O(1) |

> Where d = number of digits.

---

[⬅ Back to Index](README.md)
