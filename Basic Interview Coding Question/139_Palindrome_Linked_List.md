# 139 - Check if Linked List is Palindrome

## Problem

Check whether a singly linked list is a **palindrome** (reads the same forwards and backwards).

**Example:**
- Input: `1 -> 2 -> 3 -> 2 -> 1 -> NULL` → **Palindrome**
- Input: `1 -> 2 -> 3 -> 4 -> NULL` → **Not a Palindrome**

---

## Logic

1. Find the **middle** of the list using slow & fast pointers.
2. **Reverse** the second half of the list.
3. **Compare** the first half with the reversed second half node by node.
4. If all nodes match → it's a palindrome.

### Visual:

```
List: 1 -> 2 -> 3 -> 2 -> 1

Step 1: Find middle → 3
Step 2: Reverse second half → 1 -> 2
  First half:  1 -> 2 -> 3
  Second half: 1 -> 2

Step 3: Compare
  1 == 1 ✓
  2 == 2 ✓
  → Palindrome!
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

struct Node* reverseList(struct Node* head) {
    struct Node* prev = NULL;
    struct Node* curr = head;
    while (curr != NULL) {
        struct Node* next = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}

int isPalindrome(struct Node* head) {
    if (head == NULL || head->next == NULL)
        return 1;

    // Find middle
    struct Node* slow = head;
    struct Node* fast = head;
    while (fast->next != NULL && fast->next->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
    }

    // Reverse second half
    struct Node* secondHalf = reverseList(slow->next);

    // Compare both halves
    struct Node* first = head;
    struct Node* second = secondHalf;
    int result = 1;

    while (second != NULL) {
        if (first->data != second->data) {
            result = 0;
            break;
        }
        first = first->next;
        second = second->next;
    }

    // Restore the list (optional but good practice)
    slow->next = reverseList(secondHalf);

    return result;
}

int main() {
    struct Node* head = createNode(1);
    head->next = createNode(2);
    head->next->next = createNode(3);
    head->next->next->next = createNode(2);
    head->next->next->next->next = createNode(1);

    if (isPalindrome(head))
        printf("Palindrome\n");
    else
        printf("Not a Palindrome\n");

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

Node* reverseList(Node* head) {
    Node* prev = NULL;
    Node* curr = head;
    while (curr) {
        Node* next = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}

bool isPalindrome(Node* head) {
    if (!head || !head->next) return true;

    // Find middle
    Node* slow = head;
    Node* fast = head;
    while (fast->next && fast->next->next) {
        slow = slow->next;
        fast = fast->next->next;
    }

    // Reverse second half
    Node* secondHalf = reverseList(slow->next);

    // Compare both halves
    Node* first = head;
    Node* second = secondHalf;
    bool result = true;

    while (second) {
        if (first->data != second->data) {
            result = false;
            break;
        }
        first = first->next;
        second = second->next;
    }

    // Restore the list
    slow->next = reverseList(secondHalf);

    return result;
}

int main() {
    Node* head = new Node(1);
    head->next = new Node(2);
    head->next->next = new Node(3);
    head->next->next->next = new Node(2);
    head->next->next->next->next = new Node(1);

    if (isPalindrome(head))
        cout << "Palindrome" << endl;
    else
        cout << "Not a Palindrome" << endl;

    return 0;
}
```

### Python

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

def reverse_list(head):
    prev = None
    curr = head
    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node
    return prev

def is_palindrome(head):
    if not head or not head.next:
        return True

    # Find middle
    slow = head
    fast = head
    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next

    # Reverse second half
    second_half = reverse_list(slow.next)

    # Compare both halves
    first = head
    second = second_half
    result = True

    while second:
        if first.data != second.data:
            result = False
            break
        first = first.next
        second = second.next

    # Restore the list
    slow.next = reverse_list(second_half)

    return result

head = Node(1)
head.next = Node(2)
head.next.next = Node(3)
head.next.next.next = Node(2)
head.next.next.next.next = Node(1)

if is_palindrome(head):
    print("Palindrome")
else:
    print("Not a Palindrome")
```

---

## Sample Output

```
Palindrome
```

---

## Complexity

| Approach | Time | Space |
|----------|------|-------|
| Reverse second half & compare | O(n) | O(1) |
| Using a stack | O(n) | O(n) |
| Copy to array & check | O(n) | O(n) |

**Best approach:** Reverse second half — O(1) extra space, single pass to find middle + one pass to compare.

---
