# 130 - Insert a Node (Beginning, End, Middle)

## Problem

Insert a node at the **beginning**, **end**, or at a **given position** in a singly linked list.

**Example:**
- List: `10 -> 20 -> 30 -> NULL`
- Insert `5` at beginning → `5 -> 10 -> 20 -> 30 -> NULL`
- Insert `40` at end → `5 -> 10 -> 20 -> 30 -> 40 -> NULL`
- Insert `25` at position 3 → `5 -> 10 -> 25 -> 20 -> 30 -> 40 -> NULL`

---

## Logic

### Insert at Beginning
1. Create a new node.
2. Point new node's `next` to current `head`.
3. Update `head` to the new node.

### Insert at End
1. Create a new node.
2. Traverse to the last node.
3. Point last node's `next` to the new node.

### Insert at Position (1-indexed)
1. Create a new node.
2. Traverse to the node at `position - 1`.
3. Point new node's `next` to the next of current node.
4. Point current node's `next` to the new node.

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

// Insert at Beginning
struct Node* insertAtBeginning(struct Node* head, int data) {
    struct Node* newNode = createNode(data);
    newNode->next = head;
    return newNode;
}

// Insert at End
struct Node* insertAtEnd(struct Node* head, int data) {
    struct Node* newNode = createNode(data);
    if (head == NULL) return newNode;

    struct Node* temp = head;
    while (temp->next != NULL)
        temp = temp->next;
    temp->next = newNode;
    return head;
}

// Insert at Position (1-indexed)
struct Node* insertAtPosition(struct Node* head, int data, int pos) {
    struct Node* newNode = createNode(data);
    if (pos == 1) {
        newNode->next = head;
        return newNode;
    }

    struct Node* temp = head;
    for (int i = 1; i < pos - 1 && temp != NULL; i++)
        temp = temp->next;

    if (temp == NULL) {
        printf("Position out of range\n");
        free(newNode);
        return head;
    }

    newNode->next = temp->next;
    temp->next = newNode;
    return head;
}

int main() {
    struct Node* head = NULL;

    head = insertAtEnd(head, 10);
    head = insertAtEnd(head, 20);
    head = insertAtEnd(head, 30);
    printf("Original: ");
    display(head);

    head = insertAtBeginning(head, 5);
    printf("After insert 5 at beginning: ");
    display(head);

    head = insertAtEnd(head, 40);
    printf("After insert 40 at end: ");
    display(head);

    head = insertAtPosition(head, 25, 3);
    printf("After insert 25 at position 3: ");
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

Node* insertAtBeginning(Node* head, int data) {
    Node* newNode = new Node(data);
    newNode->next = head;
    return newNode;
}

Node* insertAtEnd(Node* head, int data) {
    Node* newNode = new Node(data);
    if (!head) return newNode;

    Node* temp = head;
    while (temp->next)
        temp = temp->next;
    temp->next = newNode;
    return head;
}

Node* insertAtPosition(Node* head, int data, int pos) {
    Node* newNode = new Node(data);
    if (pos == 1) {
        newNode->next = head;
        return newNode;
    }

    Node* temp = head;
    for (int i = 1; i < pos - 1 && temp; i++)
        temp = temp->next;

    if (!temp) {
        cout << "Position out of range" << endl;
        delete newNode;
        return head;
    }

    newNode->next = temp->next;
    temp->next = newNode;
    return head;
}

int main() {
    Node* head = NULL;

    head = insertAtEnd(head, 10);
    head = insertAtEnd(head, 20);
    head = insertAtEnd(head, 30);
    cout << "Original: ";
    display(head);

    head = insertAtBeginning(head, 5);
    cout << "After insert 5 at beginning: ";
    display(head);

    head = insertAtEnd(head, 40);
    cout << "After insert 40 at end: ";
    display(head);

    head = insertAtPosition(head, 25, 3);
    cout << "After insert 25 at position 3: ";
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

def insert_at_beginning(head, data):
    new_node = Node(data)
    new_node.next = head
    return new_node

def insert_at_end(head, data):
    new_node = Node(data)
    if not head:
        return new_node
    temp = head
    while temp.next:
        temp = temp.next
    temp.next = new_node
    return head

def insert_at_position(head, data, pos):
    new_node = Node(data)
    if pos == 1:
        new_node.next = head
        return new_node

    temp = head
    for _ in range(pos - 2):
        if not temp:
            print("Position out of range")
            return head
        temp = temp.next

    if not temp:
        print("Position out of range")
        return head

    new_node.next = temp.next
    temp.next = new_node
    return head

# Build list
head = None
for val in [10, 20, 30]:
    head = insert_at_end(head, val)
print("Original:", end=" ")
display(head)

head = insert_at_beginning(head, 5)
print("After insert 5 at beginning:", end=" ")
display(head)

head = insert_at_end(head, 40)
print("After insert 40 at end:", end=" ")
display(head)

head = insert_at_position(head, 25, 3)
print("After insert 25 at position 3:", end=" ")
display(head)
```

---

## Sample Output

```
Original: 10 -> 20 -> 30 -> NULL
After insert 5 at beginning: 5 -> 10 -> 20 -> 30 -> NULL
After insert 40 at end: 5 -> 10 -> 20 -> 30 -> 40 -> NULL
After insert 25 at position 3: 5 -> 10 -> 25 -> 20 -> 30 -> 40 -> NULL
```

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Insert at Beginning | O(1) | O(1) |
| Insert at End | O(n) | O(1) |
| Insert at Position | O(n) | O(1) |

---
