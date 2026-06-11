# 003 - Count Vowels and Consonants in a String

## Problem

Count the number of vowels and consonants in a given string.

**Example:**
- Input: `hello world`
- Output: `Vowels: 3, Consonants: 7`

---

## Logic

1. Loop through each character of the string.
2. If the character is `a, e, i, o, u` (upper or lower) → it is a vowel.
3. If it is an alphabet but not a vowel → it is a consonant.
4. Ignore spaces, digits, and special characters.

---

## Code

### C

```c
#include <stdio.h>
#include <ctype.h>

int main() {
    char str[200];
    int vowels = 0, consonants = 0;

    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    for (int i = 0; str[i] != '\0'; i++) {
        char ch = tolower(str[i]);
        if (ch >= 'a' && ch <= 'z') {
            if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u')
                vowels++;
            else
                consonants++;
        }
    }

    printf("Vowels: %d\n", vowels);
    printf("Consonants: %d\n", consonants);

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
    int vowels = 0, consonants = 0;

    cout << "Enter a string: ";
    getline(cin, str);

    for (char ch : str) {
        ch = tolower(ch);
        if (ch >= 'a' && ch <= 'z') {
            if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u')
                vowels++;
            else
                consonants++;
        }
    }

    cout << "Vowels: " << vowels << endl;
    cout << "Consonants: " << consonants << endl;

    return 0;
}
```

### Python

```python
def count_vowels_consonants(s):
    vowels = 0
    consonants = 0
    vowel_set = "aeiouAEIOU"

    for ch in s:
        if ch.isalpha():
            if ch in vowel_set:
                vowels += 1
            else:
                consonants += 1

    return vowels, consonants

str_input = input("Enter a string: ")
v, c = count_vowels_consonants(str_input)
print("Vowels:", v)
print("Consonants:", c)
```

---

## Sample Output

```
Enter a string: hello world
Vowels: 3
Consonants: 7
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
