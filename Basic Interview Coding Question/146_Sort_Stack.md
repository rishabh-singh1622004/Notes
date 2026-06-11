# 146 - Sort a Stack

## Problem

Sort a stack in **ascending order** (smallest on top) using only an additional **temporary stack**. No other data structure is allowed.

**Example:**
- Input Stack (top → bottom): `[34, 3, 31, 98, 92, 23]`
- Output Stack (top → bottom): `[3, 23, 31, 34, 92, 98]`

---

## Logic

1. Create a **temporary stack** (`tempStack`).
2. While the input stack is not empty:
   - Pop the top element (`temp`) from the input stack.
   - While `tempStack` is not empty AND its top > `temp`:
     - Pop from `tempStack` and push back to input stack.
   - Push `temp` onto `tempStack`.
3. `tempStack` now contains elements in sorted order (smallest on top).

### How it works:

```
Input:     [34, 3, 31, 98, 92, 23]  (top = 34)
TempStack: []

Step 1: temp=34, tempStack=[] → push 34 → tempStack=[34]
Step 2: temp=3,  34>3 → move 34 back → push 3 → tempStack=[3], then push 34 → [3,34]
Step 3: temp=31, 34>31 → move 34 back → push 31 → [3,31,34]
...
Final tempStack: [3, 23, 31, 34, 92, 98]
```

---

## Code

### C

```c
#include <stdio.h>

int stack[100], top = -1;
int tempStack[100], tempTop = -1;

void push(int s[], int* t, int val) { s[++(*t)] = val; }
int pop(int s[], int* t) { return s[(*t)--]; }
int peek(int s[], int t) { return s[t]; }
int isEmpty(int t) { return t == -1; }

void sortStack() {
    while (!isEmpty(top)) {
        int temp = pop(stack, &top);

        while (!isEmpty(tempTop) && peek(tempStack, tempTop) > temp)
            push(stack, &top, pop(tempStack, &tempTop));

        push(tempStack, &tempTop, temp);
    }

    // Copy back to original stack
    while (!isEmpty(tempTop))
        push(stack, &top, pop(tempStack, &tempTop));
}

int main() {
    int arr[] = {34, 3, 31, 98, 92, 23};
    int n = 6;

    for (int i = 0; i < n; i++)
        push(stack, &top, arr[i]);

    sortStack();

    printf("Sorted Stack (top to bottom): ");
    while (!isEmpty(top))
        printf("%d ", pop(stack, &top));
    printf("\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <stack>
using namespace std;

void sortStack(stack<int>& s) {
    stack<int> tempStack;

    while (!s.empty()) {
        int temp = s.top();
        s.pop();

        while (!tempStack.empty() && tempStack.top() > temp) {
            s.push(tempStack.top());
            tempStack.pop();
        }
        tempStack.push(temp);
    }

    // Copy back (so smallest is on top)
    while (!tempStack.empty()) {
        s.push(tempStack.top());
        tempStack.pop();
    }
}

int main() {
    stack<int> s;
    int arr[] = {34, 3, 31, 98, 92, 23};

    for (int x : arr) s.push(x);

    sortStack(s);

    cout << "Sorted Stack (top to bottom): ";
    while (!s.empty()) {
        cout << s.top() << " ";
        s.pop();
    }
    cout << endl;

    return 0;
}
```

### Python

```python
def sort_stack(stack):
    temp_stack = []

    while stack:
        temp = stack.pop()

        while temp_stack and temp_stack[-1] > temp:
            stack.append(temp_stack.pop())

        temp_stack.append(temp)

    # Copy back (smallest on top)
    while temp_stack:
        stack.append(temp_stack.pop())

    return stack

stack = [34, 3, 31, 98, 92, 23]
sort_stack(stack)

print("Sorted Stack (top to bottom):", end=" ")
while stack:
    print(stack.pop(), end=" ")
print()
```

---

## Sample Output

```
Sorted Stack (top to bottom): 3 23 31 34 92 98
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| Best | O(n) | O(n) |
| Average | O(n²) | O(n) |
| Worst | O(n²) | O(n) |

> Uses one extra stack. Similar to insertion sort logic applied on a stack.

---
