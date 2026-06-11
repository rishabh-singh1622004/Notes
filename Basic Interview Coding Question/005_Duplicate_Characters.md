# 005 - Find Duplicate Characters in a String

## Problem

Find and print all characters that appear more than once in a string.

**Example:**
- Input: `programming`
- Output: `r g m`

---

## Logic

1. Count the frequency of each character.
2. Print characters whose count is greater than 1.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str[200];
    int count[256] = {0};

    printf("Enter a string: ");
    scanf("%s", str);

    for (int i = 0; str[i] != '\0'; i++) {
        count[(unsigned char)str[i]]++;
    }

    printf("Duplicate characters: ");
    for (int i = 0; i < 256; i++) {
        if (count[i] > 1)
            printf("%c ", i);
    }
    printf("\n");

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
    int count[256] = {0};

    cout << "Enter a string: ";
    cin >> str;

    for (char ch : str) {
        count[(unsigned char)ch]++;
    }

    cout << "Duplicate characters: ";
    for (int i = 0; i < 256; i++) {
        if (count[i] > 1)
            cout << (char)i << " ";
    }
    cout << endl;

    return 0;
}
```

### Python

```python
def find_duplicates(s):
    freq = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1

    duplicates = [ch for ch, count in freq.items() if count > 1]
    return duplicates

str_input = input("Enter a string: ")
result = find_duplicates(str_input)
print("Duplicate characters:", ' '.join(result))
```

---

## Sample Output

```
Enter a string: programming
Duplicate characters: g m r
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) — fixed 256 char set |

---

[⬅ Back to Index](README.md)
