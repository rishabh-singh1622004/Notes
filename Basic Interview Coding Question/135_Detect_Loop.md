# 135 - Detect Loop in a Linked List

## Problem

Detect whether a singly linked list contains a **cycle (loop)**.

**Example:**
- Input: `10 -> 20 -> 30 -> 40 -> 20` (40 points back to 20)
- Output: `Loop detected`

---

## Logic (Floyd's Cycle Detection — Tortoise and Hare)

1. Use two pointers: `slow` (moves 1 step) and `fast` (moves 2 steps).
2. If there's a loop, `fast` will eventually **meet** `slow` inside the loop.
3. If `fast` reaches `NULL`, there's **no loop**.

### Why it works:

```
If a loop exists:
  - fast enters the loop first
  - slow enters later
  - fast "catches up" to slow by 1 step each iteration
  - they must meet eventually

No loop:
  - fast reaches NULL → stop
```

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

struct Node* createNode(int data) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->next = NULL;
    return newNode;
}

int detectLoop(struct Node* head) {
    struct Node* slow = head;
    struct Node* fast = head;

    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast)
            return 1;
    }
    return 0;
}

int main() {
    struct Node* head = createNode(10);
    head->next = createNode(20);
    head->next->next = createNode(30);
    head->next->next->next = createNode(40);

    // Create a loop: 40 -> 20
    head->next->next->next->next = head->next;

    if (detectLoop(head))
        printf("Loop detected\n");
    else
        printf("No loop\n");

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
    Node(int val) : data(val), next(NULL) {}
};

bool detectLoop(Node* head) {
    Node* slow = head;
    Node* fast = head;

    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast)
            return true;
    }
    return false;
}

int main() {
    Node* head = new Node(10);
    head->next = new Node(20);
    head->next->next = new Node(30);
    head->next->next->next = new Node(40);

    // Create a loop: 40 -> 20
    head->next->next->next->next = head->next;

    if (detectLoop(head))
        cout << "Loop detected" << endl;
    else
        cout << "No loop" << endl;

    return 0;
}
```

### Python

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

def detect_loop(head):
    slow = head
    fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False

head = Node(10)
head.next = Node(20)
head.next.next = Node(30)
head.next.next.next = Node(40)

# Create a loop: 40 -> 20
head.next.next.next.next = head.next

if detect_loop(head):
    print("Loop detected")
else:
    print("No loop")
```

---

## Sample Output

```
Loop detected
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Floyd's (Slow & Fast Pointer) | O(n) | O(1) |
| Using HashSet / Visited flag | O(n) | O(n) |

**Best approach:** Floyd's Cycle Detection — O(1) extra space.

---
