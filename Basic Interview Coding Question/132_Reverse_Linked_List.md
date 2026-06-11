# 132 - Reverse a Linked List

## Problem

Reverse a singly linked list.

**Example:**
- Input: `10 -> 20 -> 30 -> 40 -> NULL`
- Output: `40 -> 30 -> 20 -> 10 -> NULL`

---

## Logic

### Iterative Approach (3-pointer technique)
1. Use three pointers: `prev = NULL`, `curr = head`, `next = NULL`.
2. For each node:
   - Save `next = curr->next`
   - Reverse the link: `curr->next = prev`
   - Move `prev` and `curr` one step forward.
3. When `curr` becomes `NULL`, `prev` is the new head.

### Visual:

```
Step 0: NULL   10 -> 20 -> 30 -> 40 -> NULL
               prev  curr

Step 1: NULL <- 10   20 -> 30 -> 40 -> NULL
               prev  curr

Step 2: NULL <- 10 <- 20   30 -> 40 -> NULL
                     prev  curr

...until curr == NULL, prev = new head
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
    while (head != NULL) {
        printf("%d -> ", head->data);
        head = head->next;
    }
    printf("NULL\n");
}

struct Node* reverseList(struct Node* head) {
    struct Node* prev = NULL;
    struct Node* curr = head;
    struct Node* next = NULL;

    while (curr != NULL) {
        next = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}

int main() {
    struct Node* head = createNode(10);
    head->next = createNode(20);
    head->next->next = createNode(30);
    head->next->next->next = createNode(40);

    printf("Original: ");
    display(head);

    head = reverseList(head);
    printf("Reversed: ");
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
    while (head) {
        cout << head->data << " -> ";
        head = head->next;
    }
    cout << "NULL" << endl;
}

Node* reverseList(Node* head) {
    Node* prev = NULL;
    Node* curr = head;
    Node* next = NULL;

    while (curr) {
        next = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}

int main() {
    Node* head = new Node(10);
    head->next = new Node(20);
    head->next->next = new Node(30);
    head->next->next->next = new Node(40);

    cout << "Original: ";
    display(head);

    head = reverseList(head);
    cout << "Reversed: ";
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

def reverse_list(head):
    prev = None
    curr = head
    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node
    return prev

head = Node(10)
head.next = Node(20)
head.next.next = Node(30)
head.next.next.next = Node(40)

print("Original:", end=" ")
display(head)

head = reverse_list(head)
print("Reversed:", end=" ")
display(head)
```

---

## Sample Output

```
Original: 10 -> 20 -> 30 -> 40 -> NULL
Reversed: 40 -> 30 -> 20 -> 10 -> NULL
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Iterative | O(n) | O(1) |
| Recursive | O(n) | O(n) — call stack |

---
