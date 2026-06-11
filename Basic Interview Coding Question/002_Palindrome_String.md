# 002 - Check Palindrome String

## Problem

Check if a given string reads the same forwards and backwards.

**Example:**
- Input: `madam` → Output: `Palindrome`
- Input: `hello` → Output: `Not Palindrome`

---

## Logic

1. Compare the first character with the last, second with second-last, and so on.
2. If all pairs match → Palindrome.
3. If any pair does not match → Not Palindrome.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int isPalindrome(char str[]) {
    int left = 0;
    int right = strlen(str) - 1;

    while (left < right) {
        if (str[left] != str[right])
            return 0;
        left++;
        right--;
    }
    return 1;
}

int main() {
    char str[100];
    printf("Enter a string: ");
    scanf("%s", str);

    if (isPalindrome(str))
        printf("%s is a Palindrome\n", str);
    else
        printf("%s is Not a Palindrome\n", str);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

bool isPalindrome(string str) {
    int left = 0;
    int right = str.length() - 1;

    while (left < right) {
        if (str[left] != str[right])
            return false;
        left++;
        right--;
    }
    return true;
}

int main() {
    string str;
    cout << "Enter a string: ";
    cin >> str;

    if (isPalindrome(str))
        cout << str << " is a Palindrome" << endl;
    else
        cout << str << " is Not a Palindrome" << endl;

    return 0;
}
```

### Python

```python
def is_palindrome(s):
    return s == s[::-1]

str_input = input("Enter a string: ")

if is_palindrome(str_input):
    print(str_input, "is a Palindrome")
else:
    print(str_input, "is Not a Palindrome")
```

---

## Sample Output

```
Enter a string: madam
madam is a Palindrome

Enter a string: hello
hello is Not a Palindrome
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
