# 150 - Implement Queue Using Linked List

## Problem

Implement a queue using a linked list with the following operations:
- **Enqueue** – Add an element to the rear.
- **Dequeue** – Remove an element from the front.
- **Peek/Front** – Get the front element.
- **isEmpty** – Check if the queue is empty.

**Example:**
```
Enqueue: 10, 20, 30
Queue: 10 -> 20 -> 30
Dequeue → 10
Front → 20
```

---

## Logic

1. Maintain two pointers: `front` and `rear`.
2. On **enqueue**, create a new node and link it at the `rear`.
3. On **dequeue**, remove the node at `front` and move `front` to the next node.
4. Queue is empty when `front` is `NULL`.

> **Advantage over array:** No fixed size limit, no wasted space.

---

## Code

### C

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node* next;
} Node;

Node* front = NULL;
Node* rear = NULL;

int isEmpty() {
    return front == NULL;
}

void enqueue(int val) {
    Node* newNode = (Node*)malloc(sizeof(Node));
    newNode->data = val;
    newNode->next = NULL;

    if (rear == NULL) {
        front = rear = newNode;
    } else {
        rear->next = newNode;
        rear = newNode;
    }
    printf("Enqueued: %d\n", val);
}

int dequeue() {
    if (isEmpty()) {
        printf("Queue Underflow\n");
        return -1;
    }
    Node* temp = front;
    int val = temp->data;
    front = front->next;

    if (front == NULL) rear = NULL;

    free(temp);
    return val;
}

int peek() {
    if (isEmpty()) {
        printf("Queue is empty\n");
        return -1;
    }
    return front->data;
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
using namespace std;

struct Node {
    int data;
    Node* next;
    Node(int val) : data(val), next(nullptr) {}
};

class Queue {
    Node* front;
    Node* rear;

public:
    Queue() : front(nullptr), rear(nullptr) {}

    bool isEmpty() {
        return front == nullptr;
    }

    void enqueue(int val) {
        Node* newNode = new Node(val);
        if (rear == nullptr) {
            front = rear = newNode;
        } else {
            rear->next = newNode;
            rear = newNode;
        }
        cout << "Enqueued: " << val << endl;
    }

    int dequeue() {
        if (isEmpty()) {
            cout << "Queue Underflow" << endl;
            return -1;
        }
        Node* temp = front;
        int val = temp->data;
        front = front->next;

        if (front == nullptr) rear = nullptr;

        delete temp;
        return val;
    }

    int peek() {
        if (isEmpty()) {
            cout << "Queue is empty" << endl;
            return -1;
        }
        return front->data;
    }

    ~Queue() {
        while (!isEmpty()) dequeue();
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
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class Queue:
    def __init__(self):
        self.front = None
        self.rear = None

    def is_empty(self):
        return self.front is None

    def enqueue(self, val):
        new_node = Node(val)
        if self.rear is None:
            self.front = self.rear = new_node
        else:
            self.rear.next = new_node
            self.rear = new_node
        print(f"Enqueued: {val}")

    def dequeue(self):
        if self.is_empty():
            print("Queue Underflow")
            return -1
        val = self.front.data
        self.front = self.front.next
        if self.front is None:
            self.rear = None
        return val

    def peek(self):
        if self.is_empty():
            print("Queue is empty")
            return -1
        return self.front.data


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
| Enqueue | O(1) | O(1) per node |
| Dequeue | O(1) | O(1) |
| Peek | O(1) | O(1) |
| Overall Space | — | O(n) |

---

[⬅ Back to Index](0-index.md)
