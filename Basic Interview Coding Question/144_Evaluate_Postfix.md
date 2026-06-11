# 144 - Evaluate Postfix Expression

## Problem

Evaluate a **Postfix (Reverse Polish Notation)** expression using a stack.

**Example:**
- Input: `"23*54*+9-"` → Output: `17`
  - Explanation: `(2*3) + (5*4) - 9 = 6 + 20 - 9 = 17`

---

## Logic

1. Scan the postfix expression left to right.
2. If the character is a **digit** → push it onto the stack.
3. If it's an **operator** (`+`, `-`, `*`, `/`) → pop two operands, apply the operator, push the result.
   - Second popped = left operand, First popped = right operand.
4. After scanning, the stack contains the **final result**.

### How it works:

```
Expression: "23*54*+9-"

'2' → push 2           Stack: [2]
'3' → push 3           Stack: [2, 3]
'*' → pop 3, 2 → 2*3=6 → push 6   Stack: [6]
'5' → push 5           Stack: [6, 5]
'4' → push 4           Stack: [6, 5, 4]
'*' → pop 4, 5 → 5*4=20 → push 20  Stack: [6, 20]
'+' → pop 20, 6 → 6+20=26 → push 26 Stack: [26]
'9' → push 9           Stack: [26, 9]
'-' → pop 9, 26 → 26-9=17 → push 17 Stack: [17]

Result: 17
```

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int evaluate(char* expr) {
    int stack[100];
    int top = -1;

    for (int i = 0; expr[i] != '\0'; i++) {
        char ch = expr[i];

        if (isdigit(ch)) {
            stack[++top] = ch - '0';
        } else {
            int b = stack[top--];
            int a = stack[top--];

            switch (ch) {
                case '+': stack[++top] = a + b; break;
                case '-': stack[++top] = a - b; break;
                case '*': stack[++top] = a * b; break;
                case '/': stack[++top] = a / b; break;
            }
        }
    }
    return stack[top];
}

int main() {
    char expr[] = "23*54*+9-";
    printf("Result: %d\n", evaluate(expr));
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

int evaluate(string expr) {
    stack<int> s;

    for (char ch : expr) {
        if (isdigit(ch)) {
            s.push(ch - '0');
        } else {
            int b = s.top(); s.pop();
            int a = s.top(); s.pop();

            switch (ch) {
                case '+': s.push(a + b); break;
                case '-': s.push(a - b); break;
                case '*': s.push(a * b); break;
                case '/': s.push(a / b); break;
            }
        }
    }
    return s.top();
}

int main() {
    string expr = "23*54*+9-";
    cout << "Result: " << evaluate(expr) << endl;
    return 0;
}
```

### Python

```python
def evaluate(expr):
    stack = []

    for ch in expr:
        if ch.isdigit():
            stack.append(int(ch))
        else:
            b = stack.pop()
            a = stack.pop()

            if ch == '+': stack.append(a + b)
            elif ch == '-': stack.append(a - b)
            elif ch == '*': stack.append(a * b)
            elif ch == '/': stack.append(int(a / b))

    return stack[-1]

expr = "23*54*+9-"
print("Result:", evaluate(expr))
```

---

## Sample Output

```
Result: 17
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| All cases | O(n) | O(n) |

> Where `n` is the length of the expression. Each character is processed once.

---
