# 016 - Concatenate Two Strings Without Library Function

## Problem

Join two strings together without using `strcat()` or similar built-in functions.

**Example:**
- Input: `hello`, `world`
- Output: `helloworld`

---

## Logic

1. Find the end of the first string.
2. Copy each character of the second string after the first string.
3. Add the null terminator at the end.

---

## Code

### C

```c
#include <stdio.h>

void concatenate(char str1[], char str2[]) {
    int i = 0, j = 0;

    // Move to end of str1
    while (str1[i] != '\0')
        i++;

    // Copy str2 to end of str1
    while (str2[j] != '\0') {
        str1[i] = str2[j];
        i++;
        j++;
    }
    str1[i] = '\0';
}

int main() {
    char str1[200], str2[100];
    printf("Enter first string: ");
    scanf("%s", str1);
    printf("Enter second string: ");
    scanf("%s", str2);

    concatenate(str1, str2);
    printf("Concatenated: %s\n", str1);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

string concatenate(string str1, string str2) {
    string result = "";
    for (char ch : str1) result += ch;
    for (char ch : str2) result += ch;
    return result;
}

int main() {
    string str1, str2;
    cout << "Enter first string: ";
    cin >> str1;
    cout << "Enter second string: ";
    cin >> str2;

    cout << "Concatenated: " << concatenate(str1, str2) << endl;

    return 0;
}
```

### Python

```python
def concatenate(s1, s2):
    result = ""
    for ch in s1:
        result += ch
    for ch in s2:
        result += ch
    return result

str1 = input("Enter first string: ")
str2 = input("Enter second string: ")

print("Concatenated:", concatenate(str1, str2))
```

---

## Sample Output

```
Enter first string: hello
Enter second string: world
Concatenated: helloworld
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n + m) | O(n + m) |

> Where n = length of first string, m = length of second string.

---

[⬅ Back to Index](README.md)
