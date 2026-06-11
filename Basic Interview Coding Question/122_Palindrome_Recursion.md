# 122 – Palindrome Check Using Recursion

## Problem

Check if a given string is a palindrome using recursion.

**Palindrome:** A string that reads the same forward and backward.

**Example:**
```
Input: "madam"
Output: Palindrome

Input: "hello"
Output: Not a Palindrome
```

---

## Logic

1. **Base case:** If `start >= end`, the string is a palindrome (all characters matched).
2. **Check:** If `str[start] != str[end]`, it's NOT a palindrome.
3. **Recursive case:** Check the next inner pair → `isPalindrome(str, start+1, end-1)`.

### How it works:

```
isPalindrome("madam", 0, 4)
  'm' == 'm' ✓ → isPalindrome("madam", 1, 3)
  'a' == 'a' ✓ → isPalindrome("madam", 2, 2)
  start >= end → return true ✓

isPalindrome("hello", 0, 4)
  'h' != 'o' ✗ → return false
```

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int isPalindrome(char str[], int start, int end) {
    if (start >= end)
        return 1;
    if (str[start] != str[end])
        return 0;
    return isPalindrome(str, start + 1, end - 1);
}

int main() {
    char str[100];
    printf("Enter a string: ");
    scanf("%s", str);

    if (isPalindrome(str, 0, strlen(str) - 1))
        printf("Palindrome\n");
    else
        printf("Not a Palindrome\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

bool isPalindrome(string &str, int start, int end) {
    if (start >= end)
        return true;
    if (str[start] != str[end])
        return false;
    return isPalindrome(str, start + 1, end - 1);
}

int main() {
    string str;
    cout << "Enter a string: ";
    cin >> str;

    if (isPalindrome(str, 0, str.length() - 1))
        cout << "Palindrome" << endl;
    else
        cout << "Not a Palindrome" << endl;

    return 0;
}
```

### Python

```python
def is_palindrome(s, start, end):
    if start >= end:
        return True
    if s[start] != s[end]:
        return False
    return is_palindrome(s, start + 1, end - 1)

s = input("Enter a string: ")
if is_palindrome(s, 0, len(s) - 1):
    print("Palindrome")
else:
    print("Not a Palindrome")
```

---

## Sample Output

```
Enter a string: madam
Palindrome
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n) — checks at most n/2 pairs |
| Space | O(n) — recursion stack depth |
