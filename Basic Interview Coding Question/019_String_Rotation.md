# 019 - Check if Two Strings are Rotation of Each Other

## Problem

Check if one string is a rotation of another string.

**Example:**
- Input: `abcde`, `cdeab` → Output: `Yes, rotation`
- Input: `abcde`, `abced` → Output: `No, not a rotation`

---

## Logic

1. If lengths are different → Not a rotation.
2. Concatenate the first string with itself: `str1 + str1`.
3. If `str2` is a substring of this concatenated string → it is a rotation.

**Why this works:**  
`abcde` + `abcde` = `abcdeabcde` — this contains all possible rotations like `bcdea`, `cdeab`, `deabc`, etc.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int isRotation(char str1[], char str2[]) {
    int len1 = strlen(str1);
    int len2 = strlen(str2);

    if (len1 != len2)
        return 0;

    char temp[200];
    strcpy(temp, str1);
    strcat(temp, str1);

    if (strstr(temp, str2) != NULL)
        return 1;
    return 0;
}

int main() {
    char str1[100], str2[100];
    printf("Enter first string: ");
    scanf("%s", str1);
    printf("Enter second string: ");
    scanf("%s", str2);

    if (isRotation(str1, str2))
        printf("Yes, '%s' is a rotation of '%s'\n", str2, str1);
    else
        printf("No, not a rotation\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

bool isRotation(string str1, string str2) {
    if (str1.length() != str2.length())
        return false;

    string temp = str1 + str1;
    return temp.find(str2) != string::npos;
}

int main() {
    string str1, str2;
    cout << "Enter first string: ";
    cin >> str1;
    cout << "Enter second string: ";
    cin >> str2;

    if (isRotation(str1, str2))
        cout << "Yes, '" << str2 << "' is a rotation of '" << str1 << "'" << endl;
    else
        cout << "No, not a rotation" << endl;

    return 0;
}
```

### Python

```python
def is_rotation(s1, s2):
    if len(s1) != len(s2):
        return False
    return s2 in (s1 + s1)

str1 = input("Enter first string: ")
str2 = input("Enter second string: ")

if is_rotation(str1, str2):
    print(f"Yes, '{str2}' is a rotation of '{str1}'")
else:
    print("No, not a rotation")
```

---

## Sample Output

```
Enter first string: abcde
Enter second string: cdeab
Yes, 'cdeab' is a rotation of 'abcde'
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(n) |

---

[⬅ Back to Index](README.md)
