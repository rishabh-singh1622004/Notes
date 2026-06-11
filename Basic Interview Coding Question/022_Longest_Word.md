# 022 - Find Longest Word in a String

## Problem

Find and print the longest word from a given sentence.

**Example:**
- Input: `I love programming`
- Output: `programming`

---

## Logic

1. Split the string into words.
2. Compare the length of each word.
3. Track the word with the maximum length.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str[200];
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);
    str[strcspn(str, "\n")] = '\0';

    char longest[100] = "";
    int maxLen = 0;

    char *token = strtok(str, " ");
    while (token != NULL) {
        int len = strlen(token);
        if (len > maxLen) {
            maxLen = len;
            strcpy(longest, token);
        }
        token = strtok(NULL, " ");
    }

    printf("Longest word: %s (length: %d)\n", longest, maxLen);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
#include <sstream>
using namespace std;

int main() {
    string str;
    cout << "Enter a string: ";
    getline(cin, str);

    stringstream ss(str);
    string word, longest = "";

    while (ss >> word) {
        if (word.length() > longest.length())
            longest = word;
    }

    cout << "Longest word: " << longest << " (length: " << longest.length() << ")" << endl;

    return 0;
}
```

### Python

```python
str_input = input("Enter a string: ")
words = str_input.split()
longest = max(words, key=len)
print(f"Longest word: {longest} (length: {len(longest)})")
```

---

## Sample Output

```
Enter a string: I love programming
Longest word: programming (length: 11)
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(n) |

---

[⬅ Back to Index](README.md)
