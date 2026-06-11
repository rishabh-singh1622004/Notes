# 136 - Find Nth Node from End

## Problem

Find the **Nth node from the end** of a singly linked list.

**Example:**
- Input: `10 -> 20 -> 30 -> 40 -> 50 -> NULL`, N = `2`
- Output: `40` (2nd node from end)

---

## Logic (Two-Pointer Technique)

1. Place both `first` and `second` pointers at `head`.
2. Move `first` pointer **N steps** ahead.
3. Now move **both pointers** one step at a time.
4. When `first` reaches `NULL`, `second` is at the Nth node from end.

### Visual (N = 2):

```
List: 10 -> 20 -> 30 -> 40 -> 50 -> NULL

Step 1: Move first 2 steps ahead
  second = 10, first = 30

Step 2: Move both together
  second = 20, first = 40
  second = 30, first = 50
  second = 40, first = NULL  ← stop, answer = 40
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

int nthFromEnd(struct Node* head, int n) {
    struct Node* first = head;
    struct Node* second = head;

    // Move first n steps ahead
    for (int i = 0; i < n; i++) {
        if (first == NULL) {
            printf("N is greater than the length of the list\n");
            return -1;
        }
        first = first->next;
    }

    // Move both until first reaches NULL
    while (first != NULL) {
        first = first->next;
        second = second->next;
    }

    return second->data;
}

int main() {
    struct Node* head = createNode(10);
    head->next = createNode(20);
    head->next->next = createNode(30);
    head->next->next->next = createNode(40);
    head->next->next->next->next = createNode(50);

    int n = 2;
    printf("%dth node from end = %d\n", n, nthFromEnd(head, n));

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

int nthFromEnd(Node* head, int n) {
    Node* first = head;
    Node* second = head;

    for (int i = 0; i < n; i++) {
        if (!first) {
            cout << "N is greater than the length of the list" << endl;
            return -1;
        }
        first = first->next;
    }

    while (first) {
        first = first->next;
        second = second->next;
    }

    return second->data;
}

int main() {
    Node* head = new Node(10);
    head->next = new Node(20);
    head->next->next = new Node(30);
    head->next->next->next = new Node(40);
    head->next->next->next->next = new Node(50);

    int n = 2;
    cout << n << "th node from end = " << nthFromEnd(head, n) << endl;

    return 0;
}
```

### Python

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

def nth_from_end(head, n):
    first = head
    second = head

    for _ in range(n):
        if not first:
            print("N is greater than the length of the list")
            return -1
        first = first.next

    while first:
        first = first.next
        second = second.next

    return second.data

head = Node(10)
head.next = Node(20)
head.next.next = Node(30)
head.next.next.next = Node(40)
head.next.next.next.next = Node(50)

n = 2
print(f"{n}th node from end = {nth_from_end(head, n)}")
```

---

## Sample Output

```
2th node from end = 40
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Two-Pointer (single pass) | O(n) | O(1) |
| Find length, then traverse (len - n) | O(n) — two passes | O(1) |

**Best approach:** Two-pointer — only one traversal needed.

---
