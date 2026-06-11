# 178 - Find ASCII Value of a Character

## Problem

Given a character, find its ASCII value.

**Example:**
- Input: `A`
- Output: `ASCII value of A is 65`

---

## Logic

1. Every character has a corresponding integer ASCII value.
2. Simply cast the character to an integer (or use `ord()` in Python).

---

## Code

### C

```c
#include <stdio.h>

int main() {
    char ch;
    printf("Enter a character: ");
    scanf("%c", &ch);

    printf("ASCII value of %c is %d\n", ch, ch);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    char ch;
    cout << "Enter a character: ";
    cin >> ch;

    cout << "ASCII value of " << ch << " is " << (int)ch << endl;

    return 0;
}
```

### Python

```python
ch = input("Enter a character: ")
print(f"ASCII value of {ch} is {ord(ch)}")
```

---

## Sample Output

```
Enter a character: A
ASCII value of A is 65

Enter a character: z
ASCII value of z is 122
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) | O(1) |

---

[⬅ Back to Index](0-index.md)
