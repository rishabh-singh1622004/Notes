# 012 - Convert String to Uppercase / Lowercase

## Problem

Convert a given string to all uppercase or all lowercase.

**Example:**
- Input: `Hello World`
- Uppercase Output: `HELLO WORLD`
- Lowercase Output: `hello world`

---

## Logic

- **Lowercase to Uppercase:** Subtract 32 from ASCII value (or use `toupper()`).
- **Uppercase to Lowercase:** Add 32 to ASCII value (or use `tolower()`).
- Each lowercase letter `a-z` has ASCII 97–122.
- Each uppercase letter `A-Z` has ASCII 65–90.

---

## Code

### C

```c
#include <stdio.h>
#include <ctype.h>

int main() {
    char str[200];
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    printf("Uppercase: ");
    for (int i = 0; str[i] != '\0'; i++)
        printf("%c", toupper(str[i]));

    printf("Lowercase: ");
    for (int i = 0; str[i] != '\0'; i++)
        printf("%c", tolower(str[i]));

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string str;
    cout << "Enter a string: ";
    getline(cin, str);

    string upper = str, lower = str;

    for (char &ch : upper) ch = toupper(ch);
    for (char &ch : lower) ch = tolower(ch);

    cout << "Uppercase: " << upper << endl;
    cout << "Lowercase: " << lower << endl;

    return 0;
}
```

### Python

```python
str_input = input("Enter a string: ")

print("Uppercase:", str_input.upper())
print("Lowercase:", str_input.lower())
```

---

## Sample Output

```
Enter a string: Hello World
Uppercase: HELLO WORLD
Lowercase: hello world
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(n) |

---

[⬅ Back to Index](README.md)
