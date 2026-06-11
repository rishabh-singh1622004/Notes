# 141 - Implement Stack Using Linked List

## Problem

Implement a **Stack** using a **Singly Linked List** with operations:
- `push(x)` — Insert element at the top
- `pop()` — Remove and return the top element
- `peek()` — Return the top element
- `isEmpty()` — Check if the stack is empty

**Example:**
```
push(10), push(20), push(30)
Stack: 30 → 20 → 10

pop()  → 30
Stack: 20 → 10
```

---

## Logic

1. Each node stores data and a pointer to the next node.
2. **Push:** Create a new node, point it to the current top, update top.
3. **Pop:** Store top's data, move top to next node, return data.
4. **Peek:** Return top's data.
5. No overflow (dynamic memory), only underflow when empty.

---

## Code

### C

```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node* next;
};

struct Node* top = NULL;

void push(int x) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = x;
    newNode->next = top;
    top = newNode;
}

int pop() {
    if (top == NULL) {
        printf("Stack Underflow\n");
        return -1;
    }
    int val = top->data;
    struct Node* temp = top;
    top = top->next;
    free(temp);
    return val;
}

int peek() {
    if (top == NULL) {
        printf("Stack is empty\n");
        return -1;
    }
    return top->data;
}

int isEmpty() {
    return top == NULL;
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

struct Node {
    int data;
    Node* next;
    Node(int val) : data(val), next(nullptr) {}
};

class Stack {
    Node* top;

public:
    Stack() : top(nullptr) {}

    void push(int x) {
        Node* newNode = new Node(x);
        newNode->next = top;
        top = newNode;
    }

    int pop() {
        if (!top) {
            cout << "Stack Underflow" << endl;
            return -1;
        }
        int val = top->data;
        Node* temp = top;
        top = top->next;
        delete temp;
        return val;
    }

    int peek() {
        if (!top) {
            cout << "Stack is empty" << endl;
            return -1;
        }
        return top->data;
    }

    bool isEmpty() {
        return top == nullptr;
    }

    ~Stack() {
        while (top) {
            Node* temp = top;
            top = top->next;
            delete temp;
        }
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
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class Stack:
    def __init__(self):
        self.top = None

    def push(self, x):
        new_node = Node(x)
        new_node.next = self.top
        self.top = new_node

    def pop(self):
        if self.is_empty():
            print("Stack Underflow")
            return -1
        val = self.top.data
        self.top = self.top.next
        return val

    def peek(self):
        if self.is_empty():
            print("Stack is empty")
            return -1
        return self.top.data

    def is_empty(self):
        return self.top is None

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

> **Advantage over array:** No fixed size limit — grows dynamically.

---
