# 142 - Check Balanced Parentheses

## Problem

Given a string containing only `(`, `)`, `{`, `}`, `[`, `]`, check if the parentheses are **balanced**.

**Example:**
- Input: `"{[()]}"`  → Output: `Balanced`
- Input: `"{[(])}"`  → Output: `Not Balanced`
- Input: `"((()))"` → Output: `Balanced`

---

## Logic

1. Traverse the string character by character.
2. If it's an **opening bracket** (`(`, `{`, `[`) → push onto the stack.
3. If it's a **closing bracket** → check if the stack is empty (unmatched) or if the top doesn't match → **not balanced**.
4. After traversal, if the stack is **empty** → balanced, otherwise not.

### Matching Pairs:
- `(` matches `)`
- `{` matches `}`
- `[` matches `]`

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int isBalanced(char* str) {
    char stack[100];
    int top = -1;

    for (int i = 0; str[i] != '\0'; i++) {
        char ch = str[i];

        if (ch == '(' || ch == '{' || ch == '[') {
            stack[++top] = ch;
        } else if (ch == ')' || ch == '}' || ch == ']') {
            if (top == -1) return 0;

            char open = stack[top--];
            if ((ch == ')' && open != '(') ||
                (ch == '}' && open != '{') ||
                (ch == ']' && open != '['))
                return 0;
        }
    }
    return top == -1;
}

int main() {
    char str[] = "{[()]}";

    if (isBalanced(str))
        printf("Balanced\n");
    else
        printf("Not Balanced\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

bool isBalanced(string str) {
    stack<char> s;

    for (char ch : str) {
        if (ch == '(' || ch == '{' || ch == '[') {
            s.push(ch);
        } else if (ch == ')' || ch == '}' || ch == ']') {
            if (s.empty()) return false;

            char open = s.top();
            s.pop();

            if ((ch == ')' && open != '(') ||
                (ch == '}' && open != '{') ||
                (ch == ']' && open != '['))
                return false;
        }
    }
    return s.empty();
}

int main() {
    string str = "{[()]}";

    if (isBalanced(str))
        cout << "Balanced" << endl;
    else
        cout << "Not Balanced" << endl;

    return 0;
}
```

### Python

```python
def is_balanced(s):
    stack = []
    matching = {')': '(', '}': '{', ']': '['}

    for ch in s:
        if ch in '({[':
            stack.append(ch)
        elif ch in ')}]':
            if not stack or stack[-1] != matching[ch]:
                return False
            stack.pop()

    return len(stack) == 0

s = "{[()]}"
print("Balanced" if is_balanced(s) else "Not Balanced")
```

---

## Sample Output

```
Balanced
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| All cases | O(n) | O(n) |

> Where `n` is the length of the string. Worst case: all opening brackets pushed to stack.

---
