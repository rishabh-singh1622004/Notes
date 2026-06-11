# 020 - Count Words in a String

## Problem

Count the number of words in a given string.

**Example:**
- Input: `hello world how are you`
- Output: `5`

---

## Logic

1. Words are separated by spaces.
2. Count transitions from a space to a non-space character.
3. Handle multiple spaces and leading/trailing spaces correctly.

---

## Code

### C

```c
#include <stdio.h>

int countWords(char str[]) {
    int count = 0;
    int inWord = 0;

    for (int i = 0; str[i] != '\0'; i++) {
        if (str[i] != ' ' && str[i] != '\n') {
            if (!inWord) {
                count++;
                inWord = 1;
            }
        } else {
            inWord = 0;
        }
    }
    return count;
}

int main() {
    char str[200];
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    printf("Number of words: %d\n", countWords(str));

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
#include <sstream>
using namespace std;

int countWords(string str) {
    stringstream ss(str);
    string word;
    int count = 0;

    while (ss >> word)
        count++;

    return count;
}

int main() {
    string str;
    cout << "Enter a string: ";
    getline(cin, str);

    cout << "Number of words: " << countWords(str) << endl;

    return 0;
}
```

### Python

```python
str_input = input("Enter a string: ")
word_count = len(str_input.split())
print("Number of words:", word_count)
```

---

## Sample Output

```
Enter a string: hello world how are you
Number of words: 5
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
