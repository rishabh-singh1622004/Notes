# 006 - Remove Duplicate Characters from a String

## Problem

Remove all duplicate characters from a string so each character appears only once.

**Example:**
- Input: `programming`
- Output: `progamin`

---

## Logic

1. Use a boolean/visited array to track which characters have already been seen.
2. Traverse the string — if the character is not seen before, keep it.
3. If already seen, skip it.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

void removeDuplicates(char str[]) {
    int visited[256] = {0};
    int j = 0;

    for (int i = 0; str[i] != '\0'; i++) {
        if (!visited[(unsigned char)str[i]]) {
            visited[(unsigned char)str[i]] = 1;
            str[j++] = str[i];
        }
    }
    str[j] = '\0';
}

int main() {
    char str[200];
    printf("Enter a string: ");
    scanf("%s", str);

    removeDuplicates(str);
    printf("After removing duplicates: %s\n", str);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

string removeDuplicates(string str) {
    bool visited[256] = {false};
    string result = "";

    for (char ch : str) {
        if (!visited[(unsigned char)ch]) {
            visited[(unsigned char)ch] = true;
            result += ch;
        }
    }
    return result;
}

int main() {
    string str;
    cout << "Enter a string: ";
    cin >> str;

    cout << "After removing duplicates: " << removeDuplicates(str) << endl;

    return 0;
}
```

### Python

```python
def remove_duplicates(s):
    seen = set()
    result = []
    for ch in s:
        if ch not in seen:
            seen.add(ch)
            result.append(ch)
    return ''.join(result)

str_input = input("Enter a string: ")
print("After removing duplicates:", remove_duplicates(str_input))
```

---

## Sample Output

```
Enter a string: programming
After removing duplicates: progamin
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) — fixed 256 char set |

---

[⬅ Back to Index](README.md)
