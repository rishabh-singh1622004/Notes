# 015 - Compare Two Strings Without Library Function

## Problem

Compare two strings character by character without using `strcmp()` or similar built-in functions.

**Example:**
- Input: `hello`, `hello` → Output: `Strings are equal`
- Input: `hello`, `world` → Output: `Strings are not equal`

---

## Logic

1. Compare characters at each position one by one.
2. If any position has a mismatch → strings are not equal.
3. If one string ends before the other → not equal.
4. If all characters match and both end at the same point → equal.

---

## Code

### C

```c
#include <stdio.h>

int compareStrings(char str1[], char str2[]) {
    int i = 0;
    while (str1[i] != '\0' && str2[i] != '\0') {
        if (str1[i] != str2[i])
            return 0;
        i++;
    }
    return (str1[i] == '\0' && str2[i] == '\0');
}

int main() {
    char str1[100], str2[100];
    printf("Enter first string: ");
    scanf("%s", str1);
    printf("Enter second string: ");
    scanf("%s", str2);

    if (compareStrings(str1, str2))
        printf("Strings are equal\n");
    else
        printf("Strings are not equal\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

bool compareStrings(string str1, string str2) {
    if (str1.length() != str2.length())
        return false;

    for (int i = 0; i < str1.length(); i++) {
        if (str1[i] != str2[i])
            return false;
    }
    return true;
}

int main() {
    string str1, str2;
    cout << "Enter first string: ";
    cin >> str1;
    cout << "Enter second string: ";
    cin >> str2;

    if (compareStrings(str1, str2))
        cout << "Strings are equal" << endl;
    else
        cout << "Strings are not equal" << endl;

    return 0;
}
```

### Python

```python
def compare_strings(s1, s2):
    if len(s1) != len(s2):
        return False
    for i in range(len(s1)):
        if s1[i] != s2[i]:
            return False
    return True

str1 = input("Enter first string: ")
str2 = input("Enter second string: ")

if compare_strings(str1, str2):
    print("Strings are equal")
else:
    print("Strings are not equal")
```

---

## Sample Output

```
Enter first string: hello
Enter second string: hello
Strings are equal
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
