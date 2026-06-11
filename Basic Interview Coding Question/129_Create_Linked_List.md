# 129 - Create and Display a Singly Linked List

## Problem

Create a singly linked list from given values and display all elements.

**Example:**
- Input: `10 → 20 → 30 → 40`
- Output: `10 -> 20 -> 30 -> 40 -> NULL`

---

## Logic

1. Define a **Node** structure with `data` and a pointer to the `next` node.
2. Create each node dynamically and link them together.
3. Traverse from `head` to `NULL`, printing each node's data.

### Visual:

```
head → [10 | •] → [20 | •] → [30 | •] → [40 | NULL]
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

void display(struct Node* head) {
    struct Node* temp = head;
    while (temp != NULL) {
        printf("%d -> ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}

int main() {
    struct Node* head = createNode(10);
    head->next = createNode(20);
    head->next->next = createNode(30);
    head->next->next->next = createNode(40);

    display(head);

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

void display(Node* head) {
    Node* temp = head;
    while (temp != NULL) {
        cout << temp->data << " -> ";
        temp = temp->next;
    }
    cout << "NULL" << endl;
}

int main() {
    Node* head = new Node(10);
    head->next = new Node(20);
    head->next->next = new Node(30);
    head->next->next->next = new Node(40);

    display(head);

    return 0;
}
```

### Python

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

def display(head):
    temp = head
    while temp:
        print(temp.data, end=" -> ")
        temp = temp.next
    print("NULL")

head = Node(10)
head.next = Node(20)
head.next.next = Node(30)
head.next.next.next = Node(40)

display(head)
```

---

## Sample Output

```
10 -> 20 -> 30 -> 40 -> NULL
```

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Create (n nodes) | O(n) | O(n) |
| Display | O(n) | O(1) |

---
