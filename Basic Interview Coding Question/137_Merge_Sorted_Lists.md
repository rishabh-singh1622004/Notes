# 137 - Merge Two Sorted Linked Lists

## Problem

Merge two sorted singly linked lists into a single sorted linked list.

**Example:**
- List 1: `1 -> 3 -> 5 -> NULL`
- List 2: `2 -> 4 -> 6 -> NULL`
- Output: `1 -> 2 -> 3 -> 4 -> 5 -> 6 -> NULL`

---

## Logic

1. Create a **dummy node** to simplify edge cases.
2. Use a `tail` pointer starting at the dummy node.
3. Compare heads of both lists:
   - Attach the **smaller** node to `tail->next`.
   - Move that list's pointer forward.
4. When one list is exhausted, attach the remaining part of the other list.
5. Return `dummy->next` as the merged head.

### Visual:

```
L1: 1 -> 3 -> 5
L2: 2 -> 4 -> 6

Compare 1 vs 2 → pick 1
Compare 3 vs 2 → pick 2
Compare 3 vs 4 → pick 3
Compare 5 vs 4 → pick 4
Compare 5 vs 6 → pick 5
Remaining: 6

Result: 1 -> 2 -> 3 -> 4 -> 5 -> 6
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

struct Node* mergeSorted(struct Node* l1, struct Node* l2) {
    struct Node dummy;
    struct Node* tail = &dummy;
    dummy.next = NULL;

    while (l1 != NULL && l2 != NULL) {
        if (l1->data <= l2->data) {
            tail->next = l1;
            l1 = l1->next;
        } else {
            tail->next = l2;
            l2 = l2->next;
        }
        tail = tail->next;
    }

    tail->next = (l1 != NULL) ? l1 : l2;
    return dummy.next;
}

int main() {
    struct Node* l1 = createNode(1);
    l1->next = createNode(3);
    l1->next->next = createNode(5);

    struct Node* l2 = createNode(2);
    l2->next = createNode(4);
    l2->next->next = createNode(6);

    printf("List 1: ");
    display(l1);
    printf("List 2: ");
    display(l2);

    struct Node* merged = mergeSorted(l1, l2);
    printf("Merged: ");
    display(merged);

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

Node* mergeSorted(Node* l1, Node* l2) {
    Node dummy(0);
    Node* tail = &dummy;

    while (l1 && l2) {
        if (l1->data <= l2->data) {
            tail->next = l1;
            l1 = l1->next;
        } else {
            tail->next = l2;
            l2 = l2->next;
        }
        tail = tail->next;
    }

    tail->next = l1 ? l1 : l2;
    return dummy.next;
}

int main() {
    Node* l1 = new Node(1);
    l1->next = new Node(3);
    l1->next->next = new Node(5);

    Node* l2 = new Node(2);
    l2->next = new Node(4);
    l2->next->next = new Node(6);

    cout << "List 1: ";
    display(l1);
    cout << "List 2: ";
    display(l2);

    Node* merged = mergeSorted(l1, l2);
    cout << "Merged: ";
    display(merged);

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

def merge_sorted(l1, l2):
    dummy = Node(0)
    tail = dummy

    while l1 and l2:
        if l1.data <= l2.data:
            tail.next = l1
            l1 = l1.next
        else:
            tail.next = l2
            l2 = l2.next
        tail = tail.next

    tail.next = l1 if l1 else l2
    return dummy.next

# List 1: 1 -> 3 -> 5
l1 = Node(1)
l1.next = Node(3)
l1.next.next = Node(5)

# List 2: 2 -> 4 -> 6
l2 = Node(2)
l2.next = Node(4)
l2.next.next = Node(6)

print("List 1:", end=" ")
display(l1)
print("List 2:", end=" ")
display(l2)

merged = merge_sorted(l1, l2)
print("Merged:", end=" ")
display(merged)
```

---

## Sample Output

```
List 1: 1 -> 3 -> 5 -> NULL
List 2: 2 -> 4 -> 6 -> NULL
Merged: 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> NULL
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| All | O(n + m) | O(1) |

Where `n` and `m` are the lengths of the two lists. No extra nodes are created — existing nodes are re-linked.

---
