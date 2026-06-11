# 179 - Check if a Number is Positive, Negative, or Zero

## Problem

Given a number, determine whether it is positive, negative, or zero.

**Example:**
- Input: `-7`
- Output: `Negative`

---

## Logic

1. If the number is greater than 0 → Positive.
2. If the number is less than 0 → Negative.
3. If the number is equal to 0 → Zero.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);

    if (num > 0)
        printf("Positive\n");
    else if (num < 0)
        printf("Negative\n");
    else
        printf("Zero\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    int num;
    cout << "Enter a number: ";
    cin >> num;

    if (num > 0)
        cout << "Positive" << endl;
    else if (num < 0)
        cout << "Negative" << endl;
    else
        cout << "Zero" << endl;

    return 0;
}
```

### Python

```python
num = int(input("Enter a number: "))

if num > 0:
    print("Positive")
elif num < 0:
    print("Negative")
else:
    print("Zero")
```

---

## Sample Output

```
Enter a number: 10
Positive

Enter a number: -7
Negative

Enter a number: 0
Zero
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) | O(1) |

---

[⬅ Back to Index](0-index.md)
