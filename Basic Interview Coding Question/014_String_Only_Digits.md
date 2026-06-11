# 014 - Check if String Contains Only Digits

## Problem

Check whether a given string contains only numeric digits (0–9).

**Example:**
- Input: `12345` → Output: `Yes, only digits`
- Input: `123a5` → Output: `No, contains non-digit characters`

---

## Logic

1. Loop through each character of the string.
2. If any character is not between '0' and '9' → it is not a digit-only string.
3. If all characters pass → it contains only digits.

---

## Code

### C

```c
#include <stdio.h>
#include <ctype.h>

int isDigitsOnly(char str[]) {
    for (int i = 0; str[i] != '\0'; i++) {
        if (!isdigit(str[i]))
            return 0;
    }
    return 1;
}

int main() {
    char str[100];
    printf("Enter a string: ");
    scanf("%s", str);

    if (isDigitsOnly(str))
        printf("Yes, only digits\n");
    else
        printf("No, contains non-digit characters\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

bool isDigitsOnly(string str) {
    for (char ch : str) {
        if (!isdigit(ch))
            return false;
    }
    return true;
}

int main() {
    string str;
    cout << "Enter a string: ";
    cin >> str;

    if (isDigitsOnly(str))
        cout << "Yes, only digits" << endl;
    else
        cout << "No, contains non-digit characters" << endl;

    return 0;
}
```

### Python

```python
str_input = input("Enter a string: ")

if str_input.isdigit():
    print("Yes, only digits")
else:
    print("No, contains non-digit characters")
```

---

## Sample Output

```
Enter a string: 12345
Yes, only digits

Enter a string: 123a5
No, contains non-digit characters
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
