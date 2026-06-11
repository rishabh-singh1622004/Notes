# 021 - Replace a Character in a String

## Problem

Replace all occurrences of a specific character with another character in a string.

**Example:**
- Input: String = `hello world`, Replace `l` with `x`
- Output: `hexxo worxd`

---

## Logic

1. Loop through the string.
2. If the current character matches the target → replace it with the new character.

---

## Code

### C

```c
#include <stdio.h>

void replaceChar(char str[], char oldCh, char newCh) {
    for (int i = 0; str[i] != '\0'; i++) {
        if (str[i] == oldCh)
            str[i] = newCh;
    }
}

int main() {
    char str[200], oldCh, newCh;

    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    printf("Enter character to replace: ");
    scanf("%c", &oldCh);
    getchar(); // consume newline
    printf("Enter new character: ");
    scanf("%c", &newCh);

    replaceChar(str, oldCh, newCh);
    printf("Result: %s\n", str);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

string replaceChar(string str, char oldCh, char newCh) {
    for (char &ch : str) {
        if (ch == oldCh)
            ch = newCh;
    }
    return str;
}

int main() {
    string str;
    char oldCh, newCh;

    cout << "Enter a string: ";
    getline(cin, str);

    cout << "Enter character to replace: ";
    cin >> oldCh;
    cout << "Enter new character: ";
    cin >> newCh;

    cout << "Result: " << replaceChar(str, oldCh, newCh) << endl;

    return 0;
}
```

### Python

```python
str_input = input("Enter a string: ")
old_ch = input("Enter character to replace: ")
new_ch = input("Enter new character: ")

result = str_input.replace(old_ch, new_ch)
print("Result:", result)
```

---

## Sample Output

```
Enter a string: hello world
Enter character to replace: l
Enter new character: x
Result: hexxo worxd
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) — in-place for C |

---

[⬅ Back to Index](README.md)
