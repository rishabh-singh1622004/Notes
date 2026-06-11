# 138 - Remove Duplicates from Sorted Linked List

## Problem

Remove duplicate nodes from a **sorted** singly linked list so each element appears only once.

**Example:**
- Input: `1 -> 1 -> 2 -> 3 -> 3 -> 3 -> 4 -> NULL`
- Output: `1 -> 2 -> 3 -> 4 -> NULL`

---

## Logic

1. Start from `head`, use a `current` pointer.
2. Compare `current->data` with `current->next->data`.
3. If they're **equal** → skip the next node (delete it).
4. If they're **different** → move `current` forward.
5. Repeat until the end of the list.

### Visual:

```
1 -> 1 -> 2 -> 3 -> 3 -> 4

curr=1, next=1 → equal → skip → 1 -> 2 -> 3 -> 3 -> 4
curr=1, next=2 → different → move
curr=2, next=3 → different → move
curr=3, next=3 → equal → skip → 1 -> 2 -> 3 -> 4
curr=3, next=4 → different → move
curr=4, next=NULL → done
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

void removeDuplicates(struct Node* head) {
    struct Node* current = head;

    while (current != NULL && current->next != NULL) {
        if (current->data == current->next->data) {
            struct Node* temp = current->next;
            current->next = temp->next;
            free(temp);
        } else {
            current = current->next;
        }
    }
}

int main() {
    struct Node* head = createNode(1);
    head->next = createNode(1);
    head->next->next = createNode(2);
    head->next->next->next = createNode(3);
    head->next->next->next->next = createNode(3);
    head->next->next->next->next->next = createNode(3);
    head->next->next->next->next->next->next = createNode(4);

    printf("Before: ");
    display(head);

    removeDuplicates(head);

    printf("After:  ");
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

void removeDuplicates(Node* head) {
    Node* current = head;

    while (current && current->next) {
        if (current->data == current->next->data) {
            Node* temp = current->next;
            current->next = temp->next;
            delete temp;
        } else {
            current = current->next;
        }
    }
}

int main() {
    Node* head = new Node(1);
    head->next = new Node(1);
    head->next->next = new Node(2);
    head->next->next->next = new Node(3);
    head->next->next->next->next = new Node(3);
    head->next->next->next->next->next = new Node(3);
    head->next->next->next->next->next->next = new Node(4);

    cout << "Before: ";
    display(head);

    removeDuplicates(head);

    cout << "After:  ";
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

def remove_duplicates(head):
    current = head
    while current and current.next:
        if current.data == current.next.data:
            current.next = current.next.next
        else:
            current = current.next

head = Node(1)
head.next = Node(1)
head.next.next = Node(2)
head.next.next.next = Node(3)
head.next.next.next.next = Node(3)
head.next.next.next.next.next = Node(3)
head.next.next.next.next.next.next = Node(4)

print("Before:", end=" ")
display(head)

remove_duplicates(head)

print("After: ", end=" ")
display(head)
```

---

## Sample Output

```
Before: 1 -> 1 -> 2 -> 3 -> 3 -> 3 -> 4 -> NULL
After:  1 -> 2 -> 3 -> 4 -> NULL
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| All | O(n) | O(1) |

**Note:** This approach works because the list is **sorted** — duplicates are always adjacent.

---
