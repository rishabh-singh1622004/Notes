# 134 - Find Middle Element of Linked List

## Problem

Find the middle node of a singly linked list.

**Example:**
- Input: `10 -> 20 -> 30 -> 40 -> 50 -> NULL`
- Output: `Middle = 30`
- Input: `10 -> 20 -> 30 -> 40 -> NULL` (even length)
- Output: `Middle = 30` (second middle)

---

## Logic (Slow & Fast Pointer — Tortoise and Hare)

1. Use two pointers: `slow` and `fast`, both starting at `head`.
2. Move `slow` by **1 step** and `fast` by **2 steps**.
3. When `fast` reaches the end, `slow` is at the middle.

### Visual:

```
List: 10 -> 20 -> 30 -> 40 -> 50 -> NULL

Step 0: slow=10, fast=10
Step 1: slow=20, fast=30
Step 2: slow=30, fast=50  ← fast reaches end, slow = middle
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

int findMiddle(struct Node* head) {
    struct Node* slow = head;
    struct Node* fast = head;

    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow->data;
}

int main() {
    struct Node* head = createNode(10);
    head->next = createNode(20);
    head->next->next = createNode(30);
    head->next->next->next = createNode(40);
    head->next->next->next->next = createNode(50);

    printf("Middle = %d\n", findMiddle(head));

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

int findMiddle(Node* head) {
    Node* slow = head;
    Node* fast = head;

    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow->data;
}

int main() {
    Node* head = new Node(10);
    head->next = new Node(20);
    head->next->next = new Node(30);
    head->next->next->next = new Node(40);
    head->next->next->next->next = new Node(50);

    cout << "Middle = " << findMiddle(head) << endl;

    return 0;
}
```

### Python

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

def find_middle(head):
    slow = head
    fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow.data

head = Node(10)
head.next = Node(20)
head.next.next = Node(30)
head.next.next.next = Node(40)
head.next.next.next.next = Node(50)

print("Middle =", find_middle(head))
```

---

## Sample Output

```
Middle = 30
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Slow & Fast Pointer | O(n) | O(1) |
| Count length, then traverse to n/2 | O(n) | O(1) |

**Best approach:** Slow & Fast pointer — single pass, no need to count length first.

---
