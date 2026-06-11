# 143 - Reverse a String Using Stack

## Problem

Reverse a given string using a **Stack**.

**Example:**
- Input: `"hello"` → Output: `"olleh"`
- Input: `"stack"` → Output: `"kcats"`

---

## Logic

1. Push each character of the string onto the stack.
2. Pop all characters one by one — they come out in **reverse order** (LIFO).
3. Build the reversed string from the popped characters.

### How it works:

```
Input: "hello"

Push: h → e → l → l → o   (stack top = 'o')
Pop:  o → l → l → e → h   → "olleh"
```

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

void reverse(char* str) {
    int n = strlen(str);
    char stack[n];
    int top = -1;

    // Push all characters
    for (int i = 0; i < n; i++)
        stack[++top] = str[i];

    // Pop all characters
    for (int i = 0; i < n; i++)
        str[i] = stack[top--];
}

int main() {
    char str[] = "hello";
    reverse(str);
    printf("Reversed: %s\n", str);
    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

string reverseString(string str) {
    stack<char> s;

    for (char ch : str)
        s.push(ch);

    string result = "";
    while (!s.empty()) {
        result += s.top();
        s.pop();
    }
    return result;
}

int main() {
    string str = "hello";
    cout << "Reversed: " << reverseString(str) << endl;
    return 0;
}
```

### Python

```python
def reverse_string(s):
    stack = list(s)  # Push all characters
    result = ""
    while stack:
        result += stack.pop()  # Pop in reverse order
    return result

s = "hello"
print("Reversed:", reverse_string(s))
```

---

## Sample Output

```
Reversed: olleh
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| All cases | O(n) | O(n) |

> Where `n` is the length of the string. Each character is pushed and popped exactly once.

---
