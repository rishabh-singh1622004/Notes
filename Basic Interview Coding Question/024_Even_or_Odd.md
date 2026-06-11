# 024 - Check Even or Odd

## Problem

Check whether a given number is even or odd.

**Example:**
- Input: `4` → Output: `Even`
- Input: `7` → Output: `Odd`

---

## Logic

- A number is **even** if it is divisible by 2 (i.e., `n % 2 == 0`).
- Otherwise, it is **odd**.
- You can also use **bitwise AND**: if `n & 1 == 0` → even, else odd.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);

    if (n % 2 == 0)
        printf("%d is Even\n", n);
    else
        printf("%d is Odd\n", n);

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

    if (n % 2 == 0)
        cout << n << " is Even" << endl;
    else
        cout << n << " is Odd" << endl;

    return 0;
}
```

### Python

```python
n = int(input("Enter a number: "))

if n % 2 == 0:
    print(n, "is Even")
else:
    print(n, "is Odd")
```

---

## Sample Output

```
Enter a number: 4
4 is Even

Enter a number: 7
7 is Odd
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) | O(1) |

---

[⬅ Back to Index](README.md)
