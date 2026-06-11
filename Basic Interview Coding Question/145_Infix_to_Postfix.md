# 145 - Infix to Postfix Conversion

## Problem

Convert an **Infix** expression (e.g., `A+B*C`) to **Postfix** (e.g., `ABC*+`) using a stack.

**Example:**
- Input: `"A+B*C"` → Output: `"ABC*+"`
- Input: `"(A+B)*C"` → Output: `"AB+C*"`
- Input: `"A*(B+C)-D"` → Output: `"ABC+*D-"`

---

## Logic

1. Create an empty stack (for operators) and an empty result string.
2. Scan the infix expression left to right:
   - **Operand** (letter/digit) → add directly to result.
   - **`(`** → push onto stack.
   - **`)`** → pop and add to result until `(` is found (discard `(`).
   - **Operator** → pop and add to result while stack top has **higher or equal precedence**, then push current operator.
3. After scanning, pop all remaining operators to result.

### Precedence:
| Operator | Precedence |
|----------|-----------|
| `*`, `/` | 2 (higher) |
| `+`, `-` | 1 (lower) |
| `(` | 0 (lowest in stack) |

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

char stack[100];
int top = -1;

void push(char ch) { stack[++top] = ch; }
char pop() { return stack[top--]; }
char peek() { return stack[top]; }
int isEmpty() { return top == -1; }

int precedence(char ch) {
    if (ch == '*' || ch == '/') return 2;
    if (ch == '+' || ch == '-') return 1;
    return 0;
}

void infixToPostfix(char* infix, char* postfix) {
    int j = 0;

    for (int i = 0; infix[i] != '\0'; i++) {
        char ch = infix[i];

        if (isalnum(ch)) {
            postfix[j++] = ch;
        } else if (ch == '(') {
            push(ch);
        } else if (ch == ')') {
            while (!isEmpty() && peek() != '(')
                postfix[j++] = pop();
            pop(); // Remove '('
        } else {
            while (!isEmpty() && precedence(peek()) >= precedence(ch))
                postfix[j++] = pop();
            push(ch);
        }
    }

    while (!isEmpty())
        postfix[j++] = pop();

    postfix[j] = '\0';
}

int main() {
    char infix[] = "A*(B+C)-D";
    char postfix[100];

    infixToPostfix(infix, postfix);
    printf("Postfix: %s\n", postfix);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <stack>
#include <string>
#include <cctype>
using namespace std;

int precedence(char ch) {
    if (ch == '*' || ch == '/') return 2;
    if (ch == '+' || ch == '-') return 1;
    return 0;
}

string infixToPostfix(string infix) {
    stack<char> s;
    string postfix = "";

    for (char ch : infix) {
        if (isalnum(ch)) {
            postfix += ch;
        } else if (ch == '(') {
            s.push(ch);
        } else if (ch == ')') {
            while (!s.empty() && s.top() != '(') {
                postfix += s.top();
                s.pop();
            }
            s.pop(); // Remove '('
        } else {
            while (!s.empty() && precedence(s.top()) >= precedence(ch)) {
                postfix += s.top();
                s.pop();
            }
            s.push(ch);
        }
    }

    while (!s.empty()) {
        postfix += s.top();
        s.pop();
    }

    return postfix;
}

int main() {
    string infix = "A*(B+C)-D";
    cout << "Postfix: " << infixToPostfix(infix) << endl;
    return 0;
}
```

### Python

```python
def precedence(ch):
    if ch in ('*', '/'): return 2
    if ch in ('+', '-'): return 1
    return 0

def infix_to_postfix(infix):
    stack = []
    postfix = ""

    for ch in infix:
        if ch.isalnum():
            postfix += ch
        elif ch == '(':
            stack.append(ch)
        elif ch == ')':
            while stack and stack[-1] != '(':
                postfix += stack.pop()
            stack.pop()  # Remove '('
        else:
            while stack and precedence(stack[-1]) >= precedence(ch):
                postfix += stack.pop()
            stack.append(ch)

    while stack:
        postfix += stack.pop()

    return postfix

infix = "A*(B+C)-D"
print("Postfix:", infix_to_postfix(infix))
```

---

## Sample Output

```
Postfix: ABC+*D-
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| All cases | O(n) | O(n) |

> Where `n` is the length of the expression. Each character is pushed/popped at most once.

---
