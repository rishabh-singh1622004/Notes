# 010 - Reverse Words in a String

## Problem

Reverse the order of words in a string (not the characters).

**Example:**
- Input: `hello world program`
- Output: `program world hello`

---

## Logic

1. Split the string into words.
2. Reverse the order of words.
3. Join them back together.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

void reverseWords(char str[]) {
    char *words[100];
    int count = 0;

    char *token = strtok(str, " ");
    while (token != NULL) {
        words[count++] = token;
        token = strtok(NULL, " ");
    }

    for (int i = count - 1; i >= 0; i--) {
        printf("%s", words[i]);
        if (i > 0) printf(" ");
    }
    printf("\n");
}

int main() {
    char str[200];
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    // Remove trailing newline
    str[strcspn(str, "\n")] = '\0';

    printf("Reversed words: ");
    reverseWords(str);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
#include <sstream>
#include <vector>
using namespace std;

string reverseWords(string str) {
    vector<string> words;
    stringstream ss(str);
    string word;

    while (ss >> word) {
        words.push_back(word);
    }

    string result = "";
    for (int i = words.size() - 1; i >= 0; i--) {
        result += words[i];
        if (i > 0) result += " ";
    }
    return result;
}

int main() {
    string str;
    cout << "Enter a string: ";
    getline(cin, str);

    cout << "Reversed words: " << reverseWords(str) << endl;

    return 0;
}
```

### Python

```python
str_input = input("Enter a string: ")
words = str_input.split()
result = ' '.join(reversed(words))
print("Reversed words:", result)
```

---

## Sample Output

```
Enter a string: hello world program
Reversed words: program world hello
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(n) |

---

[⬅ Back to Index](README.md)
