# 009 - Remove Spaces from a String

## Problem

Remove all spaces from a given string.

**Example:**
- Input: `hello world program`
- Output: `helloworldprogram`

---

## Logic

1. Traverse the string character by character.
2. If the character is not a space, keep it.
3. Skip all space characters.

---

## Code

### C

```c
#include <stdio.h>

void removeSpaces(char str[]) {
    int j = 0;

    for (int i = 0; str[i] != '\0'; i++) {
        if (str[i] != ' ') {
            str[j++] = str[i];
        }
    }
    str[j] = '\0';
}

int main() {
    char str[200];
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    removeSpaces(str);
    printf("After removing spaces: %s\n", str);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

string removeSpaces(string str) {
    string result = "";
    for (char ch : str) {
        if (ch != ' ')
            result += ch;
    }
    return result;
}

int main() {
    string str;
    cout << "Enter a string: ";
    getline(cin, str);

    cout << "After removing spaces: " << removeSpaces(str) << endl;

    return 0;
}
```

### Python

```python
str_input = input("Enter a string: ")
result = str_input.replace(" ", "")
print("After removing spaces:", result)
```

---

## Sample Output

```
Enter a string: hello world program
After removing spaces: helloworldprogram
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(n) |

---

[⬅ Back to Index](README.md)
