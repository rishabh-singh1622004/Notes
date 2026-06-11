# 140 - Implement Stack Using Array

## Problem

Implement a **Stack** data structure using an array with the following operations:
- `push(x)` — Insert element x onto the stack
- `pop()` — Remove and return the top element
- `peek()` / `top()` — Return the top element without removing
- `isEmpty()` — Check if the stack is empty

**Example:**
```
push(10), push(20), push(30)
Stack: [10, 20, 30] ← top

peek() → 30
pop()  → 30
Stack: [10, 20] ← top
```

---

## Logic

1. Use an array and a variable `top` initialized to `-1`.
2. **Push:** Increment `top`, then place the element at `arr[top]`.
3. **Pop:** Return `arr[top]`, then decrement `top`.
4. **Peek:** Return `arr[top]` without changing `top`.
5. **isEmpty:** Check if `top == -1`.

---

## Code

### C

```c
#include <stdio.h>
#define MAX 100

int stack[MAX];
int top = -1;

void push(int x) {
    if (top == MAX - 1) {
        printf("Stack Overflow\n");
        return;
    }
    stack[++top] = x;
}

int pop() {
    if (top == -1) {
        printf("Stack Underflow\n");
        return -1;
    }
    return stack[top--];
}

int peek() {
    if (top == -1) {
        printf("Stack is empty\n");
        return -1;
    }
    return stack[top];
}

int isEmpty() {
    return top == -1;
}

int main() {
    push(10);
    push(20);
    push(30);

    printf("Top: %d\n", peek());
    printf("Popped: %d\n", pop());
    printf("Top after pop: %d\n", peek());
    printf("Is empty: %s\n", isEmpty() ? "Yes" : "No");

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

class Stack {
    int arr[100];
    int top;

public:
    Stack() { top = -1; }

    void push(int x) {
        if (top == 99) {
            cout << "Stack Overflow" << endl;
            return;
        }
        arr[++top] = x;
    }

    int pop() {
        if (top == -1) {
            cout << "Stack Underflow" << endl;
            return -1;
        }
        return arr[top--];
    }

    int peek() {
        if (top == -1) {
            cout << "Stack is empty" << endl;
            return -1;
        }
        return arr[top];
    }

    bool isEmpty() {
        return top == -1;
    }
};

int main() {
    Stack s;
    s.push(10);
    s.push(20);
    s.push(30);

    cout << "Top: " << s.peek() << endl;
    cout << "Popped: " << s.pop() << endl;
    cout << "Top after pop: " << s.peek() << endl;
    cout << "Is empty: " << (s.isEmpty() ? "Yes" : "No") << endl;

    return 0;
}
```

### Python

```python
class Stack:
    def __init__(self):
        self.stack = []

    def push(self, x):
        self.stack.append(x)

    def pop(self):
        if self.is_empty():
            print("Stack Underflow")
            return -1
        return self.stack.pop()

    def peek(self):
        if self.is_empty():
            print("Stack is empty")
            return -1
        return self.stack[-1]

    def is_empty(self):
        return len(self.stack) == 0

s = Stack()
s.push(10)
s.push(20)
s.push(30)

print("Top:", s.peek())
print("Popped:", s.pop())
print("Top after pop:", s.peek())
print("Is empty:", "Yes" if s.is_empty() else "No")
```

---

## Sample Output

```
Top: 30
Popped: 30
Top after pop: 20
Is empty: No
```

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Push | O(1) | O(1) |
| Pop | O(1) | O(1) |
| Peek | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Overall | — | O(n) |

> **Note:** Stack follows **LIFO** (Last In, First Out) principle.

---
