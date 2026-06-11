# 004 - Check if Two Strings are Anagram

## Problem

Two strings are **anagrams** if they contain the same characters with the same frequency, just in different order.

**Example:**
- Input: `listen`, `silent` → Output: `Anagram`
- Input: `hello`, `world` → Output: `Not Anagram`

---

## Logic

1. If lengths are different → Not Anagram.
2. Count frequency of each character in both strings.
3. If all frequencies match → Anagram.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int isAnagram(char str1[], char str2[]) {
    int count[26] = {0};

    if (strlen(str1) != strlen(str2))
        return 0;

    for (int i = 0; str1[i] != '\0'; i++) {
        count[str1[i] - 'a']++;
        count[str2[i] - 'a']--;
    }

    for (int i = 0; i < 26; i++) {
        if (count[i] != 0)
            return 0;
    }
    return 1;
}

int main() {
    char str1[100], str2[100];
    printf("Enter first string: ");
    scanf("%s", str1);
    printf("Enter second string: ");
    scanf("%s", str2);

    if (isAnagram(str1, str2))
        printf("Anagram\n");
    else
        printf("Not Anagram\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

bool isAnagram(string str1, string str2) {
    if (str1.length() != str2.length())
        return false;

    int count[26] = {0};

    for (int i = 0; i < str1.length(); i++) {
        count[str1[i] - 'a']++;
        count[str2[i] - 'a']--;
    }

    for (int i = 0; i < 26; i++) {
        if (count[i] != 0)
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

    if (isAnagram(str1, str2))
        cout << "Anagram" << endl;
    else
        cout << "Not Anagram" << endl;

    return 0;
}
```

### Python

```python
def is_anagram(s1, s2):
    return sorted(s1) == sorted(s2)

str1 = input("Enter first string: ")
str2 = input("Enter second string: ")

if is_anagram(str1, str2):
    print("Anagram")
else:
    print("Not Anagram")
```

---

## Sample Output

```
Enter first string: listen
Enter second string: silent
Anagram
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| C / C++ (Counting) | O(n) | O(1) |
| Python (Sorting) | O(n log n) | O(n) |

---

[⬅ Back to Index](README.md)
