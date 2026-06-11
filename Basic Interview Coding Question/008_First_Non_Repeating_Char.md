# 008 - First Non-Repeating Character in a String

## Problem

Find the first character in a string that does not repeat.

**Example:**
- Input: `aabbcdd`
- Output: `c`

---

## Logic

1. Count the frequency of each character.
2. Traverse the string again from the beginning.
3. The first character with frequency 1 is the answer.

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

    for (int i = 0; str[i] != '\0'; i++) {
        if (count[(unsigned char)str[i]] == 1) {
            printf("First non-repeating character: %c\n", str[i]);
            return 0;
        }
    }

    printf("No non-repeating character found\n");
    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

char firstNonRepeating(string str) {
    int count[256] = {0};

    for (char ch : str)
        count[(unsigned char)ch]++;

    for (char ch : str) {
        if (count[(unsigned char)ch] == 1)
            return ch;
    }
    return '\0';
}

int main() {
    string str;
    cout << "Enter a string: ";
    cin >> str;

    char result = firstNonRepeating(str);

    if (result != '\0')
        cout << "First non-repeating character: " << result << endl;
    else
        cout << "No non-repeating character found" << endl;

    return 0;
}
```

### Python

```python
def first_non_repeating(s):
    freq = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1

    for ch in s:
        if freq[ch] == 1:
            return ch
    return None

str_input = input("Enter a string: ")
result = first_non_repeating(str_input)

if result:
    print("First non-repeating character:", result)
else:
    print("No non-repeating character found")
```

---

## Sample Output

```
Enter a string: aabbcdd
First non-repeating character: c
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) — fixed 256 char set |

---

[⬅ Back to Index](README.md)
