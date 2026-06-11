# 001 - Reverse a String

## Problem

Given a string, reverse it and print the result.

**Example:**
- Input: `hello`
- Output: `olleh`

---

## Logic

1. Find the length of the string.
2. Start from the last character and move to the first.
3. Store or print characters in reverse order.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

void reverseString(char str[]) {
    int left = 0;
    int right = strlen(str) - 1;
    char temp;

    while (left < right) {
        temp = str[left];
        str[left] = str[right];
        str[right] = temp;
        left++;
        right--;
    }
}

int main() {
    char str[100];
    printf("Enter a string: ");
    scanf("%s", str);

    reverseString(str);
    printf("Reversed string: %s\n", str);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

string reverseString(string str) {
    int left = 0;
    int right = str.length() - 1;

    while (left < right) {
        swap(str[left], str[right]);
        left++;
        right--;
    }
    return str;
}

int main() {
    string str;
    cout << "Enter a string: ";
    cin >> str;

    cout << "Reversed string: " << reverseString(str) << endl;

    return 0;
}
```

### Python

```python
def reverse_string(s):
    return s[::-1]

str_input = input("Enter a string: ")
print("Reversed string:", reverse_string(str_input))
```

---

## Sample Output

```
Enter a string: hello
Reversed string: olleh
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
