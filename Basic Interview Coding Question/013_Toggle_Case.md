# 013 - Toggle Case of Each Character

## Problem

Convert uppercase letters to lowercase and lowercase letters to uppercase.

**Example:**
- Input: `Hello World`
- Output: `hELLO wORLD`

---

## Logic

1. Loop through each character.
2. If uppercase → convert to lowercase.
3. If lowercase → convert to uppercase.
4. Leave non-alphabetic characters unchanged.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    char str[200];
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    for (int i = 0; str[i] != '\0'; i++) {
        if (str[i] >= 'A' && str[i] <= 'Z')
            str[i] = str[i] + 32;
        else if (str[i] >= 'a' && str[i] <= 'z')
            str[i] = str[i] - 32;
    }

    printf("Toggled: %s\n", str);
    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

string toggleCase(string str) {
    for (char &ch : str) {
        if (isupper(ch))
            ch = tolower(ch);
        else if (islower(ch))
            ch = toupper(ch);
    }
    return str;
}

int main() {
    string str;
    cout << "Enter a string: ";
    getline(cin, str);

    cout << "Toggled: " << toggleCase(str) << endl;

    return 0;
}
```

### Python

```python
str_input = input("Enter a string: ")
result = str_input.swapcase()
print("Toggled:", result)
```

---

## Sample Output

```
Enter a string: Hello World
Toggled: hELLO wORLD
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) — in-place for C |

---

[⬅ Back to Index](README.md)
