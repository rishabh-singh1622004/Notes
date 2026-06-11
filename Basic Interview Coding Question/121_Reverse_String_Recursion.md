# 121 – Reverse a String Using Recursion

## Problem

Reverse a given string using recursion.

**Example:**
```
Input: "hello"
Output: "olleh"
```

---

## Logic

1. **Base case:** If the string is empty or has one character, return it as is.
2. **Recursive case:** Take the last character and append the reverse of the remaining string.
   - `reverse(str) = last_char + reverse(str without last char)`

### How it works:

```
reverse("hello")
= reverse("hell") + "o"      → wait
= reverse("hel") + "l" + "o" → wait
= reverse("he") + "l" + "l" + "o" → wait
= reverse("h") + "e" + "l" + "l" + "o" → wait
= "h" + "e" + "l" + "l" + "o"
= "olleh"  (built from right to left)
```

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

void reverse(char str[], int start, int end) {
    if (start >= end)
        return;
    char temp = str[start];
    str[start] = str[end];
    str[end] = temp;
    reverse(str, start + 1, end - 1);
}

int main() {
    char str[100];
    printf("Enter a string: ");
    scanf("%s", str);

    reverse(str, 0, strlen(str) - 1);
    printf("Reversed: %s\n", str);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

void reverse(string &str, int start, int end) {
    if (start >= end)
        return;
    swap(str[start], str[end]);
    reverse(str, start + 1, end - 1);
}

int main() {
    string str;
    cout << "Enter a string: ";
    cin >> str;

    reverse(str, 0, str.length() - 1);
    cout << "Reversed: " << str << endl;

    return 0;
}
```

### Python

```python
def reverse(s):
    if len(s) <= 1:
        return s
    return s[-1] + reverse(s[:-1])

s = input("Enter a string: ")
print(f"Reversed: {reverse(s)}")
```

---

## Sample Output

```
Enter a string: hello
Reversed: olleh
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(n) — processes each character once |
| Space | O(n) — recursion stack depth |
