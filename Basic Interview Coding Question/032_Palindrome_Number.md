# 032 - Check Palindrome Number

## Problem

Check if a number reads the same forwards and backwards.

**Example:**
- Input: `121` → Output: `Palindrome`
- Input: `123` → Output: `Not Palindrome`

---

## Logic

1. Reverse the number (same as Problem 031).
2. Compare the reversed number with the original.
3. If they are equal → Palindrome.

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
        rev = rev * 10 + temp % 10;
        temp /= 10;
    }

    if (rev == n)
        printf("%d is a Palindrome\n", n);
    else
        printf("%d is Not a Palindrome\n", n);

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
        rev = rev * 10 + temp % 10;
        temp /= 10;
    }

    if (rev == n)
        cout << n << " is a Palindrome" << endl;
    else
        cout << n << " is Not a Palindrome" << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

rev = int(str(n)[::-1])

if n == rev:
    print(n, "is a Palindrome")
else:
    print(n, "is Not a Palindrome")
```

---

## Sample Output

```
Enter a number: 121
121 is a Palindrome

Enter a number: 123
123 is Not a Palindrome
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(d) | O(1) |

> Where d = number of digits.

---

[⬅ Back to Index](README.md)
