# 153 - Reverse a Queue

## Problem

Given a queue, reverse the order of its elements.

**Example:**
```
Input Queue:  1, 2, 3, 4, 5
Output Queue: 5, 4, 3, 2, 1
```

---

## Logic

**Using a Stack:**
1. Dequeue all elements from the queue and push them onto a stack.
2. Pop all elements from the stack and enqueue them back into the queue.

> Stack reverses order naturally (LIFO), so this approach is straightforward.

**Using Recursion:**
1. Dequeue the front element.
2. Recursively reverse the remaining queue.
3. Enqueue the dequeued element at the end.

---

## Code

### C

```c
#include <stdio.h>
#define MAX 100

int queue[MAX], front = 0, rear = -1, count = 0;
int stack[MAX], top = -1;

void enqueue(int val) { queue[++rear] = val; count++; }
int dequeue() { count--; return queue[front++]; }
int isEmpty() { return count == 0; }

void push(int val) { stack[++top] = val; }
int pop() { return stack[top--]; }
int stackEmpty() { return top == -1; }

void reverseQueue() {
    while (!isEmpty()) {
        push(dequeue());
    }
    front = 0;
    rear = -1;
    count = 0;
    while (!stackEmpty()) {
        enqueue(pop());
    }
}

void printQueue() {
    for (int i = front; i <= rear; i++) {
        printf("%d ", queue[i]);
    }
    printf("\n");
}

int main() {
    enqueue(1);
    enqueue(2);
    enqueue(3);
    enqueue(4);
    enqueue(5);

    printf("Original Queue: ");
    printQueue();

    reverseQueue();

    printf("Reversed Queue: ");
    printQueue();

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <queue>
#include <stack>
using namespace std;

void reverseQueue(queue<int>& q) {
    stack<int> s;
    while (!q.empty()) {
        s.push(q.front());
        q.pop();
    }
    while (!s.empty()) {
        q.push(s.top());
        s.pop();
    }
}

void printQueue(queue<int> q) {
    while (!q.empty()) {
        cout << q.front() << " ";
        q.pop();
    }
    cout << endl;
}

int main() {
    queue<int> q;
    q.push(1);
    q.push(2);
    q.push(3);
    q.push(4);
    q.push(5);

    cout << "Original Queue: ";
    printQueue(q);

    reverseQueue(q);

    cout << "Reversed Queue: ";
    printQueue(q);

    return 0;
}
```

### Python

```python
from collections import deque

def reverse_queue(q):
    stack = []
    while q:
        stack.append(q.popleft())
    while stack:
        q.append(stack.pop())

q = deque([1, 2, 3, 4, 5])

print("Original Queue:", list(q))

reverse_queue(q)

print("Reversed Queue:", list(q))
```

---

## Sample Output

```
Original Queue: 1 2 3 4 5
Reversed Queue: 5 4 3 2 1
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Using Stack | O(n) | O(n) |
| Using Recursion | O(n) | O(n) call stack |

---

[⬅ Back to Index](0-index.md)
