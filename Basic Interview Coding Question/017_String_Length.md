# 017 - Find Length of String Without Library Function

## Problem

Find the length of a string without using `strlen()` or `len()`.

**Example:**
- Input: `hello`
- Output: `5`

---

## Logic

1. Start a counter at 0.
2. Loop through the string until the null character `\0` (in C/C++) or end is reached.
3. Increment the counter for each character.

---

## Code

### C

```c
#include <stdio.h>

int stringLength(char str[]) {
    int length = 0;
    while (str[length] != '\0')
        length++;
    return length;
}

int main() {
    char str[200];
    printf("Enter a string: ");
    scanf("%s", str);

    printf("Length: %d\n", stringLength(str));

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

int stringLength(string str) {
    int length = 0;
    for (char ch : str)
        length++;
    return length;
}

int main() {
    string str;
    cout << "Enter a string: ";
    cin >> str;

    cout << "Length: " << stringLength(str) << endl;

    return 0;
}
```

### Python

```python
def string_length(s):
    count = 0
    for ch in s:
        count += 1
    return count

str_input = input("Enter a string: ")
print("Length:", string_length(str_input))
```

---

## Sample Output

```
Enter a string: hello
Length: 5
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

---

[⬅ Back to Index](README.md)
