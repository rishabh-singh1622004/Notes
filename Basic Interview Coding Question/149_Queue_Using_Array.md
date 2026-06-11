# 149 - Implement Queue Using Array

## Problem

Implement a queue data structure using an array with the following operations:
- **Enqueue** – Add an element to the rear.
- **Dequeue** – Remove an element from the front.
- **Peek/Front** – Get the front element without removing it.
- **isEmpty** – Check if the queue is empty.

**Example:**
```
Enqueue: 10, 20, 30
Queue: [10, 20, 30]
Dequeue → 10
Front → 20
```

---

## Logic

1. Use an array with two pointers: `front` and `rear`.
2. `front` tracks the first element, `rear` tracks the last.
3. On **enqueue**, increment `rear` and insert at that position.
4. On **dequeue**, return the element at `front` and increment `front`.
5. Queue is empty when `front > rear`.

---

## Code

### C

```c
#include <stdio.h>
#define MAX 100

int queue[MAX];
int front = -1, rear = -1;

int isEmpty() {
    return front == -1 || front > rear;
}

void enqueue(int val) {
    if (rear == MAX - 1) {
        printf("Queue Overflow\n");
        return;
    }
    if (front == -1) front = 0;
    queue[++rear] = val;
    printf("Enqueued: %d\n", val);
}

int dequeue() {
    if (isEmpty()) {
        printf("Queue Underflow\n");
        return -1;
    }
    return queue[front++];
}

int peek() {
    if (isEmpty()) {
        printf("Queue is empty\n");
        return -1;
    }
    return queue[front];
}

int main() {
    enqueue(10);
    enqueue(20);
    enqueue(30);

    printf("Dequeued: %d\n", dequeue());
    printf("Front: %d\n", peek());

    return 0;
}
```

### C++

```cpp
#include <iostream>
#define MAX 100
using namespace std;

class Queue {
    int arr[MAX];
    int front, rear;

public:
    Queue() : front(-1), rear(-1) {}

    bool isEmpty() {
        return front == -1 || front > rear;
    }

    void enqueue(int val) {
        if (rear == MAX - 1) {
            cout << "Queue Overflow" << endl;
            return;
        }
        if (front == -1) front = 0;
        arr[++rear] = val;
        cout << "Enqueued: " << val << endl;
    }

    int dequeue() {
        if (isEmpty()) {
            cout << "Queue Underflow" << endl;
            return -1;
        }
        return arr[front++];
    }

    int peek() {
        if (isEmpty()) {
            cout << "Queue is empty" << endl;
            return -1;
        }
        return arr[front];
    }
};

int main() {
    Queue q;
    q.enqueue(10);
    q.enqueue(20);
    q.enqueue(30);

    cout << "Dequeued: " << q.dequeue() << endl;
    cout << "Front: " << q.peek() << endl;

    return 0;
}
```

### Python

```python
class Queue:
    def __init__(self):
        self.queue = []

    def is_empty(self):
        return len(self.queue) == 0

    def enqueue(self, val):
        self.queue.append(val)
        print(f"Enqueued: {val}")

    def dequeue(self):
        if self.is_empty():
            print("Queue Underflow")
            return -1
        return self.queue.pop(0)

    def peek(self):
        if self.is_empty():
            print("Queue is empty")
            return -1
        return self.queue[0]


q = Queue()
q.enqueue(10)
q.enqueue(20)
q.enqueue(30)

print("Dequeued:", q.dequeue())
print("Front:", q.peek())
```

---

## Sample Output

```
Enqueued: 10
Enqueued: 20
Enqueued: 30
Dequeued: 10
Front: 20
```

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Enqueue | O(1) | O(n) for array |
| Dequeue | O(1) (C/C++), O(n) (Python list) | O(1) |
| Peek | O(1) | O(1) |

> **Note:** In Python, `list.pop(0)` is O(n). For O(1) dequeue, use `collections.deque`.

---

[⬅ Back to Index](0-index.md)
