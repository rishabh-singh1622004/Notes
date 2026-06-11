# 011 - Check if String is a Substring of Another

## Problem

Check if one string exists inside another string.

**Example:**
- Input: Main = `hello world`, Sub = `world` → Output: `Found`
- Input: Main = `hello world`, Sub = `xyz` → Output: `Not Found`

---

## Logic

1. Slide through the main string.
2. At each position, check if the substring matches.
3. If a match is found → return true.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str[200], sub[100];

    printf("Enter main string: ");
    scanf("%s", str);
    printf("Enter substring: ");
    scanf("%s", sub);

    if (strstr(str, sub) != NULL)
        printf("'%s' is a substring of '%s'\n", sub, str);
    else
        printf("'%s' is NOT a substring of '%s'\n", sub, str);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string str, sub;

    cout << "Enter main string: ";
    cin >> str;
    cout << "Enter substring: ";
    cin >> sub;

    if (str.find(sub) != string::npos)
        cout << "'" << sub << "' is a substring of '" << str << "'" << endl;
    else
        cout << "'" << sub << "' is NOT a substring of '" << str << "'" << endl;

    return 0;
}
```

### Python

```python
str_input = input("Enter main string: ")
sub = input("Enter substring: ")

if sub in str_input:
    print(f"'{sub}' is a substring of '{str_input}'")
else:
    print(f"'{sub}' is NOT a substring of '{str_input}'")
```

---

## Sample Output

```
Enter main string: helloworld
Enter substring: world
'world' is a substring of 'helloworld'
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n * m) worst case | O(1) |

> Where n = length of main string, m = length of substring.

---

[⬅ Back to Index](README.md)
