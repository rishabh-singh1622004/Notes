# 133 - Find Length of a Linked List

## Problem

Find the number of nodes in a singly linked list.

**Example:**
- Input: `10 -> 20 -> 30 -> 40 -> 50 -> NULL`
- Output: `Length = 5`

---

## Logic

1. Initialize a counter to `0`.
2. Start from `head`, traverse node by node.
3. Increment counter for each node.
4. When you reach `NULL`, return the counter.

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

int getLength(struct Node* head) {
    int count = 0;
    while (head != NULL) {
        count++;
        head = head->next;
    }
    return count;
}

int main() {
    struct Node* head = createNode(10);
    head->next = createNode(20);
    head->next->next = createNode(30);
    head->next->next->next = createNode(40);
    head->next->next->next->next = createNode(50);

    printf("Length = %d\n", getLength(head));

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

int getLength(Node* head) {
    int count = 0;
    while (head) {
        count++;
        head = head->next;
    }
    return count;
}

int main() {
    Node* head = new Node(10);
    head->next = new Node(20);
    head->next->next = new Node(30);
    head->next->next->next = new Node(40);
    head->next->next->next->next = new Node(50);

    cout << "Length = " << getLength(head) << endl;

    return 0;
}
```

### Python

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

def get_length(head):
    count = 0
    while head:
        count += 1
        head = head.next
    return count

head = Node(10)
head.next = Node(20)
head.next.next = Node(30)
head.next.next.next = Node(40)
head.next.next.next.next = Node(50)

print("Length =", get_length(head))
```

---

## Sample Output

```
Length = 5
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| All | O(n) | O(1) |

---
