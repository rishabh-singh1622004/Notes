# 007 - Count Occurrences of a Character

## Problem

Count how many times a specific character appears in a string.

**Example:**
- Input: String = `hello world`, Character = `l`
- Output: `3`

---

## Logic

1. Take a string and the target character as input.
2. Loop through the string.
3. Increment a counter each time the character matches.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    char str[200], ch;
    int count = 0;

    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    printf("Enter character to count: ");
    scanf("%c", &ch);

    for (int i = 0; str[i] != '\0'; i++) {
        if (str[i] == ch)
            count++;
    }

    printf("'%c' appears %d times\n", ch, count);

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
    char ch;
    int count = 0;

    cout << "Enter a string: ";
    getline(cin, str);

    cout << "Enter character to count: ";
    cin >> ch;

    for (char c : str) {
        if (c == ch)
            count++;
    }

    cout << "'" << ch << "' appears " << count << " times" << endl;

    return 0;
}
```

### Python

```python
str_input = input("Enter a string: ")
ch = input("Enter character to count: ")

count = str_input.count(ch)
print(f"'{ch}' appears {count} times")
```

---

## Sample Output

```
Enter a string: hello world
Enter character to count: l
'l' appears 3 times
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
