# 148 - Next Greater Element

## Problem

Given an array, find the **Next Greater Element (NGE)** for each element. The NGE of an element is the **first greater element to its right**. If no greater element exists, output `-1`.

**Example:**
- Input: `[4, 5, 2, 25]`
- Output: `[5, 25, 25, -1]`

- Input: `[13, 7, 6, 12]`
- Output: `[-1, 12, 12, -1]`

---

## Logic

1. Use a **stack** to keep track of elements for which we haven't found the NGE yet.
2. Traverse the array from **right to left**:
   - Pop elements from the stack that are **≤ current element** (they can't be NGE).
   - If stack is not empty → top is the NGE.
   - If stack is empty → NGE is `-1`.
   - Push the current element onto the stack.

### How it works:

```
Array: [4, 5, 2, 25]

i=3: 25 → stack=[] → NGE=-1, push 25    Stack: [25]
i=2: 2  → stack=[25] → 25>2 → NGE=25, push 2  Stack: [25, 2]
i=1: 5  → pop 2 (2≤5), stack=[25] → 25>5 → NGE=25, push 5  Stack: [25, 5]
i=0: 4  → stack=[25,5] → 5>4 → NGE=5, push 4  Stack: [25, 5, 4]

Result: [5, 25, 25, -1]
```

---

## Code

### C

```c
#include <stdio.h>

void nextGreater(int arr[], int n, int result[]) {
    int stack[n];
    int top = -1;

    for (int i = n - 1; i >= 0; i--) {
        // Pop elements smaller than or equal to current
        while (top != -1 && stack[top] <= arr[i])
            top--;

        result[i] = (top == -1) ? -1 : stack[top];

        // Push current element
        stack[++top] = arr[i];
    }
}

int main() {
    int arr[] = {4, 5, 2, 25};
    int n = 4;
    int result[n];

    nextGreater(arr, n, result);

    printf("Element → NGE\n");
    for (int i = 0; i < n; i++)
        printf("%d → %d\n", arr[i], result[i]);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <stack>
#include <vector>
using namespace std;

vector<int> nextGreater(vector<int>& arr) {
    int n = arr.size();
    vector<int> result(n);
    stack<int> s;

    for (int i = n - 1; i >= 0; i--) {
        while (!s.empty() && s.top() <= arr[i])
            s.pop();

        result[i] = s.empty() ? -1 : s.top();

        s.push(arr[i]);
    }
    return result;
}

int main() {
    vector<int> arr = {4, 5, 2, 25};
    vector<int> result = nextGreater(arr);

    cout << "Element → NGE" << endl;
    for (int i = 0; i < arr.size(); i++)
        cout << arr[i] << " → " << result[i] << endl;

    return 0;
}
```

### Python

```python
def next_greater(arr):
    n = len(arr)
    result = [0] * n
    stack = []

    for i in range(n - 1, -1, -1):
        while stack and stack[-1] <= arr[i]:
            stack.pop()

        result[i] = stack[-1] if stack else -1

        stack.append(arr[i])

    return result

arr = [4, 5, 2, 25]
result = next_greater(arr)

print("Element → NGE")
for i in range(len(arr)):
    print(f"{arr[i]} → {result[i]}")
```

---

## Sample Output

```
Element → NGE
4 → 5
5 → 25
2 → 25
25 → -1
```

---

## Complexity

| Case | Time | Space |
|------|------|-------|
| All cases | O(n) | O(n) |

> Each element is pushed and popped from the stack **at most once**, so total operations = O(n).

---
