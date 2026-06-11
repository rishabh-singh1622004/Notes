# 131 - Delete a Node (Beginning, End, Middle)

## Problem

Delete a node from the **beginning**, **end**, or at a **given position** in a singly linked list.

**Example:**
- List: `5 -> 10 -> 20 -> 30 -> 40 -> NULL`
- Delete from beginning → `10 -> 20 -> 30 -> 40 -> NULL`
- Delete from end → `10 -> 20 -> 30 -> NULL`
- Delete at position 2 → `10 -> 30 -> NULL`

---

## Logic

### Delete from Beginning
1. Point `head` to `head->next`.
2. Free the old head node.

### Delete from End
1. Traverse to the **second last** node.
2. Free the last node.
3. Set second last node's `next` to `NULL`.

### Delete at Position (1-indexed)
1. Traverse to the node at `position - 1`.
2. Link it to the node after the one being deleted.
3. Free the deleted node.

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

// Delete from Beginning
struct Node* deleteFromBeginning(struct Node* head) {
    if (head == NULL) return NULL;
    struct Node* temp = head;
    head = head->next;
    free(temp);
    return head;
}

// Delete from End
struct Node* deleteFromEnd(struct Node* head) {
    if (head == NULL) return NULL;
    if (head->next == NULL) {
        free(head);
        return NULL;
    }

    struct Node* temp = head;
    while (temp->next->next != NULL)
        temp = temp->next;

    free(temp->next);
    temp->next = NULL;
    return head;
}

// Delete at Position (1-indexed)
struct Node* deleteAtPosition(struct Node* head, int pos) {
    if (head == NULL) return NULL;

    if (pos == 1) {
        struct Node* temp = head;
        head = head->next;
        free(temp);
        return head;
    }

    struct Node* temp = head;
    for (int i = 1; i < pos - 1 && temp->next != NULL; i++)
        temp = temp->next;

    if (temp->next == NULL) {
        printf("Position out of range\n");
        return head;
    }

    struct Node* toDelete = temp->next;
    temp->next = toDelete->next;
    free(toDelete);
    return head;
}

int main() {
    struct Node* head = createNode(5);
    head->next = createNode(10);
    head->next->next = createNode(20);
    head->next->next->next = createNode(30);
    head->next->next->next->next = createNode(40);

    printf("Original: ");
    display(head);

    head = deleteFromBeginning(head);
    printf("After delete from beginning: ");
    display(head);

    head = deleteFromEnd(head);
    printf("After delete from end: ");
    display(head);

    head = deleteAtPosition(head, 2);
    printf("After delete at position 2: ");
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

Node* deleteFromBeginning(Node* head) {
    if (!head) return NULL;
    Node* temp = head;
    head = head->next;
    delete temp;
    return head;
}

Node* deleteFromEnd(Node* head) {
    if (!head) return NULL;
    if (!head->next) {
        delete head;
        return NULL;
    }

    Node* temp = head;
    while (temp->next->next)
        temp = temp->next;

    delete temp->next;
    temp->next = NULL;
    return head;
}

Node* deleteAtPosition(Node* head, int pos) {
    if (!head) return NULL;

    if (pos == 1) {
        Node* temp = head;
        head = head->next;
        delete temp;
        return head;
    }

    Node* temp = head;
    for (int i = 1; i < pos - 1 && temp->next; i++)
        temp = temp->next;

    if (!temp->next) {
        cout << "Position out of range" << endl;
        return head;
    }

    Node* toDelete = temp->next;
    temp->next = toDelete->next;
    delete toDelete;
    return head;
}

int main() {
    Node* head = new Node(5);
    head->next = new Node(10);
    head->next->next = new Node(20);
    head->next->next->next = new Node(30);
    head->next->next->next->next = new Node(40);

    cout << "Original: ";
    display(head);

    head = deleteFromBeginning(head);
    cout << "After delete from beginning: ";
    display(head);

    head = deleteFromEnd(head);
    cout << "After delete from end: ";
    display(head);

    head = deleteAtPosition(head, 2);
    cout << "After delete at position 2: ";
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

def delete_from_beginning(head):
    if not head:
        return None
    return head.next

def delete_from_end(head):
    if not head:
        return None
    if not head.next:
        return None

    temp = head
    while temp.next.next:
        temp = temp.next
    temp.next = None
    return head

def delete_at_position(head, pos):
    if not head:
        return None

    if pos == 1:
        return head.next

    temp = head
    for _ in range(pos - 2):
        if not temp.next:
            print("Position out of range")
            return head
        temp = temp.next

    if not temp.next:
        print("Position out of range")
        return head

    temp.next = temp.next.next
    return head

# Build list: 5 -> 10 -> 20 -> 30 -> 40
head = Node(5)
head.next = Node(10)
head.next.next = Node(20)
head.next.next.next = Node(30)
head.next.next.next.next = Node(40)

print("Original:", end=" ")
display(head)

head = delete_from_beginning(head)
print("After delete from beginning:", end=" ")
display(head)

head = delete_from_end(head)
print("After delete from end:", end=" ")
display(head)

head = delete_at_position(head, 2)
print("After delete at position 2:", end=" ")
display(head)
```

---

## Sample Output

```
Original: 5 -> 10 -> 20 -> 30 -> 40 -> NULL
After delete from beginning: 10 -> 20 -> 30 -> 40 -> NULL
After delete from end: 10 -> 20 -> 30 -> NULL
After delete at position 2: 10 -> 30 -> NULL
```

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Delete from Beginning | O(1) | O(1) |
| Delete from End | O(n) | O(1) |
| Delete at Position | O(n) | O(1) |

---
