# 018 - Copy a String Without Library Function

## Problem

Copy one string to another without using `strcpy()` or similar built-in functions.

**Example:**
- Input: `hello`
- Output (copied string): `hello`

---

## Logic

1. Loop through the source string character by character.
2. Copy each character to the destination string at the same index.
3. Add the null terminator at the end.

---

## Code

### C

```c
#include <stdio.h>

void copyString(char dest[], char src[]) {
    int i = 0;
    while (src[i] != '\0') {
        dest[i] = src[i];
        i++;
    }
    dest[i] = '\0';
}

int main() {
    char src[100], dest[100];
    printf("Enter a string: ");
    scanf("%s", src);

    copyString(dest, src);
    printf("Copied string: %s\n", dest);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

string copyString(string src) {
    string dest = "";
    for (char ch : src)
        dest += ch;
    return dest;
}

int main() {
    string src;
    cout << "Enter a string: ";
    cin >> src;

    cout << "Copied string: " << copyString(src) << endl;

    return 0;
}
```

### Python

```python
def copy_string(s):
    copied = ""
    for ch in s:
        copied += ch
    return copied

str_input = input("Enter a string: ")
result = copy_string(str_input)
print("Copied string:", result)
```

---

## Sample Output

```
Enter a string: hello
Copied string: hello
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(n) |

---

[⬅ Back to Index](README.md)
