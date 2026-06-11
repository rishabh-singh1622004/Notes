# 152 - Implement Queue Using Two Stacks

## Problem

Implement a queue (FIFO) using two stacks (LIFO).

**Operations:**
- **Enqueue** – Add element to queue.
- **Dequeue** – Remove front element from queue.

**Example:**
```
Enqueue: 1, 2, 3
Dequeue → 1
Dequeue → 2
```

---

## Logic

**Two-Stack Approach:**
- **Stack1 (s1):** Used for enqueue.
- **Stack2 (s2):** Used for dequeue.

1. **Enqueue:** Push element onto `s1`.
2. **Dequeue:**
   - If `s2` is empty, pop all elements from `s1` and push them onto `s2` (this reverses the order).
   - Pop from `s2`.

> This gives amortized O(1) per operation since each element is moved at most once.

---

## Code

### C

```c
#include <stdio.h>
#define MAX 100

typedef struct {
    int arr[MAX];
    int top;
} Stack;

void init(Stack* s) { s->top = -1; }
int isEmpty(Stack* s) { return s->top == -1; }
void push(Stack* s, int val) { s->arr[++(s->top)] = val; }
int pop(Stack* s) { return s->arr[(s->top)--]; }
int peek(Stack* s) { return s->arr[s->top]; }

Stack s1, s2;

void enqueue(int val) {
    push(&s1, val);
    printf("Enqueued: %d\n", val);
}

int dequeue() {
    if (isEmpty(&s1) && isEmpty(&s2)) {
        printf("Queue is Empty\n");
        return -1;
    }
    if (isEmpty(&s2)) {
        while (!isEmpty(&s1)) {
            push(&s2, pop(&s1));
        }
    }
    return pop(&s2);
}

int main() {
    init(&s1);
    init(&s2);

    enqueue(1);
    enqueue(2);
    enqueue(3);

    printf("Dequeued: %d\n", dequeue());
    printf("Dequeued: %d\n", dequeue());

    enqueue(4);
    printf("Dequeued: %d\n", dequeue());

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <stack>
using namespace std;

class QueueUsingStacks {
    stack<int> s1, s2;

public:
    void enqueue(int val) {
        s1.push(val);
        cout << "Enqueued: " << val << endl;
    }

    int dequeue() {
        if (s1.empty() && s2.empty()) {
            cout << "Queue is Empty" << endl;
            return -1;
        }
        if (s2.empty()) {
            while (!s1.empty()) {
                s2.push(s1.top());
                s1.pop();
            }
        }
        int val = s2.top();
        s2.pop();
        return val;
    }

    int front() {
        if (s1.empty() && s2.empty()) {
            cout << "Queue is Empty" << endl;
            return -1;
        }
        if (s2.empty()) {
            while (!s1.empty()) {
                s2.push(s1.top());
                s1.pop();
            }
        }
        return s2.top();
    }
};

int main() {
    QueueUsingStacks q;
    q.enqueue(1);
    q.enqueue(2);
    q.enqueue(3);

    cout << "Dequeued: " << q.dequeue() << endl;
    cout << "Dequeued: " << q.dequeue() << endl;

    q.enqueue(4);
    cout << "Dequeued: " << q.dequeue() << endl;

    return 0;
}
```

### Python

```python
class QueueUsingStacks:
    def __init__(self):
        self.s1 = []
        self.s2 = []

    def enqueue(self, val):
        self.s1.append(val)
        print(f"Enqueued: {val}")

    def dequeue(self):
        if not self.s1 and not self.s2:
            print("Queue is Empty")
            return -1
        if not self.s2:
            while self.s1:
                self.s2.append(self.s1.pop())
        return self.s2.pop()

    def front(self):
        if not self.s1 and not self.s2:
            print("Queue is Empty")
            return -1
        if not self.s2:
            while self.s1:
                self.s2.append(self.s1.pop())
        return self.s2[-1]


q = QueueUsingStacks()
q.enqueue(1)
q.enqueue(2)
q.enqueue(3)

print("Dequeued:", q.dequeue())
print("Dequeued:", q.dequeue())

q.enqueue(4)
print("Dequeued:", q.dequeue())
```

---

## Sample Output

```
Enqueued: 1
Enqueued: 2
Enqueued: 3
Dequeued: 1
Dequeued: 2
Enqueued: 4
Dequeued: 3
```

---

## Complexity

| Operation | Time (Amortized) | Time (Worst Case) | Space |
|-----------|------------------|--------------------|-------|
| Enqueue | O(1) | O(1) | O(1) |
| Dequeue | O(1) | O(n) | O(1) |
| Overall Space | — | — | O(n) |

> Each element is pushed and popped at most twice (once to `s1`, once to `s2`), giving **amortized O(1)** per operation.

---

[⬅ Back to Index](0-index.md)
