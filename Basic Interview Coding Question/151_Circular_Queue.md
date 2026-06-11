# 151 - Implement Circular Queue

## Problem

Implement a circular queue using an array. Unlike a linear queue, a circular queue reuses the empty spaces created by dequeue operations.

**Operations:**
- **Enqueue** – Add element at rear.
- **Dequeue** – Remove element from front.
- **Peek** – View front element.
- **isFull / isEmpty** – Check queue status.

**Example:**
```
Size = 5
Enqueue: 10, 20, 30, 40, 50 → Queue Full
Dequeue → 10
Enqueue: 60 → Reuses freed slot
```

---

## Logic

1. Use an array of fixed size with `front` and `rear` pointers.
2. Move pointers circularly using modulo: `(index + 1) % size`.
3. Queue is **full** when `(rear + 1) % size == front`.
4. Queue is **empty** when `front == -1`.
5. On dequeue, if `front == rear`, reset both to `-1`.

---

## Code

### C

```c
#include <stdio.h>
#define MAX 5

int queue[MAX];
int front = -1, rear = -1;

int isFull() {
    return (rear + 1) % MAX == front;
}

int isEmpty() {
    return front == -1;
}

void enqueue(int val) {
    if (isFull()) {
        printf("Queue is Full\n");
        return;
    }
    if (front == -1) front = 0;
    rear = (rear + 1) % MAX;
    queue[rear] = val;
    printf("Enqueued: %d\n", val);
}

int dequeue() {
    if (isEmpty()) {
        printf("Queue is Empty\n");
        return -1;
    }
    int val = queue[front];
    if (front == rear) {
        front = rear = -1;
    } else {
        front = (front + 1) % MAX;
    }
    return val;
}

int peek() {
    if (isEmpty()) {
        printf("Queue is Empty\n");
        return -1;
    }
    return queue[front];
}

int main() {
    enqueue(10);
    enqueue(20);
    enqueue(30);
    enqueue(40);
    enqueue(50);

    printf("Dequeued: %d\n", dequeue());
    printf("Dequeued: %d\n", dequeue());

    enqueue(60);
    enqueue(70);

    printf("Front: %d\n", peek());

    return 0;
}
```

### C++

```cpp
#include <iostream>
#define MAX 5
using namespace std;

class CircularQueue {
    int arr[MAX];
    int front, rear;

public:
    CircularQueue() : front(-1), rear(-1) {}

    bool isFull() {
        return (rear + 1) % MAX == front;
    }

    bool isEmpty() {
        return front == -1;
    }

    void enqueue(int val) {
        if (isFull()) {
            cout << "Queue is Full" << endl;
            return;
        }
        if (front == -1) front = 0;
        rear = (rear + 1) % MAX;
        arr[rear] = val;
        cout << "Enqueued: " << val << endl;
    }

    int dequeue() {
        if (isEmpty()) {
            cout << "Queue is Empty" << endl;
            return -1;
        }
        int val = arr[front];
        if (front == rear) {
            front = rear = -1;
        } else {
            front = (front + 1) % MAX;
        }
        return val;
    }

    int peek() {
        if (isEmpty()) {
            cout << "Queue is Empty" << endl;
            return -1;
        }
        return arr[front];
    }
};

int main() {
    CircularQueue q;
    q.enqueue(10);
    q.enqueue(20);
    q.enqueue(30);
    q.enqueue(40);
    q.enqueue(50);

    cout << "Dequeued: " << q.dequeue() << endl;
    cout << "Dequeued: " << q.dequeue() << endl;

    q.enqueue(60);
    q.enqueue(70);

    cout << "Front: " << q.peek() << endl;

    return 0;
}
```

### Python

```python
class CircularQueue:
    def __init__(self, size):
        self.size = size
        self.queue = [None] * size
        self.front = -1
        self.rear = -1

    def is_full(self):
        return (self.rear + 1) % self.size == self.front

    def is_empty(self):
        return self.front == -1

    def enqueue(self, val):
        if self.is_full():
            print("Queue is Full")
            return
        if self.front == -1:
            self.front = 0
        self.rear = (self.rear + 1) % self.size
        self.queue[self.rear] = val
        print(f"Enqueued: {val}")

    def dequeue(self):
        if self.is_empty():
            print("Queue is Empty")
            return -1
        val = self.queue[self.front]
        if self.front == self.rear:
            self.front = self.rear = -1
        else:
            self.front = (self.front + 1) % self.size
        return val

    def peek(self):
        if self.is_empty():
            print("Queue is Empty")
            return -1
        return self.queue[self.front]


q = CircularQueue(5)
q.enqueue(10)
q.enqueue(20)
q.enqueue(30)
q.enqueue(40)
q.enqueue(50)

print("Dequeued:", q.dequeue())
print("Dequeued:", q.dequeue())

q.enqueue(60)
q.enqueue(70)

print("Front:", q.peek())
```

---

## Sample Output

```
Enqueued: 10
Enqueued: 20
Enqueued: 30
Enqueued: 40
Enqueued: 50
Dequeued: 10
Dequeued: 20
Enqueued: 60
Enqueued: 70
Front: 30
```

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Enqueue | O(1) | O(1) |
| Dequeue | O(1) | O(1) |
| Peek | O(1) | O(1) |
| Overall Space | — | O(n) |

> **Advantage over Linear Queue:** Reuses empty slots, no wasted space.

---

[⬅ Back to Index](0-index.md)
