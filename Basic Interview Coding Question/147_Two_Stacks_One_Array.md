# 147 - Implement Two Stacks in One Array

## Problem

Implement **two stacks** in a **single array** efficiently.

Both stacks should support:
- `push1(x)` / `push2(x)` — Push to Stack 1 / Stack 2
- `pop1()` / `pop2()` — Pop from Stack 1 / Stack 2

**Example:**
```
push1(5), push2(10), push1(15), push2(20)
pop1() → 15
pop2() → 20
```

---

## Logic

1. Use a single array of size `n`.
2. **Stack 1** starts from the **left** (index 0) and grows right.
3. **Stack 2** starts from the **right** (index n-1) and grows left.
4. **Overflow** occurs when `top1 + 1 == top2` (both stacks meet).

```
Array:  [ S1→ ... ... ←S2 ]
         ↑                ↑
        top1             top2
```

---

## Code

### C

```c
#include <stdio.h>
#define SIZE 10

int arr[SIZE];
int top1 = -1;
int top2 = SIZE;

void push1(int x) {
    if (top1 + 1 == top2) {
        printf("Stack Overflow\n");
        return;
    }
    arr[++top1] = x;
}

void push2(int x) {
    if (top1 + 1 == top2) {
        printf("Stack Overflow\n");
        return;
    }
    arr[--top2] = x;
}

int pop1() {
    if (top1 == -1) {
        printf("Stack 1 Underflow\n");
        return -1;
    }
    return arr[top1--];
}

int pop2() {
    if (top2 == SIZE) {
        printf("Stack 2 Underflow\n");
        return -1;
    }
    return arr[top2++];
}

int main() {
    push1(5);
    push1(15);
    push2(10);
    push2(20);

    printf("Popped from Stack 1: %d\n", pop1());
    printf("Popped from Stack 2: %d\n", pop2());

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

class TwoStacks {
    int* arr;
    int size;
    int top1, top2;

public:
    TwoStacks(int n) {
        size = n;
        arr = new int[n];
        top1 = -1;
        top2 = n;
    }

    void push1(int x) {
        if (top1 + 1 == top2) {
            cout << "Stack Overflow" << endl;
            return;
        }
        arr[++top1] = x;
    }

    void push2(int x) {
        if (top1 + 1 == top2) {
            cout << "Stack Overflow" << endl;
            return;
        }
        arr[--top2] = x;
    }

    int pop1() {
        if (top1 == -1) {
            cout << "Stack 1 Underflow" << endl;
            return -1;
        }
        return arr[top1--];
    }

    int pop2() {
        if (top2 == size) {
            cout << "Stack 2 Underflow" << endl;
            return -1;
        }
        return arr[top2++];
    }

    ~TwoStacks() { delete[] arr; }
};

int main() {
    TwoStacks ts(10);

    ts.push1(5);
    ts.push1(15);
    ts.push2(10);
    ts.push2(20);

    cout << "Popped from Stack 1: " << ts.pop1() << endl;
    cout << "Popped from Stack 2: " << ts.pop2() << endl;

    return 0;
}
```

### Python

```python
class TwoStacks:
    def __init__(self, n):
        self.size = n
        self.arr = [0] * n
        self.top1 = -1
        self.top2 = n

    def push1(self, x):
        if self.top1 + 1 == self.top2:
            print("Stack Overflow")
            return
        self.top1 += 1
        self.arr[self.top1] = x

    def push2(self, x):
        if self.top1 + 1 == self.top2:
            print("Stack Overflow")
            return
        self.top2 -= 1
        self.arr[self.top2] = x

    def pop1(self):
        if self.top1 == -1:
            print("Stack 1 Underflow")
            return -1
        val = self.arr[self.top1]
        self.top1 -= 1
        return val

    def pop2(self):
        if self.top2 == self.size:
            print("Stack 2 Underflow")
            return -1
        val = self.arr[self.top2]
        self.top2 += 1
        return val

ts = TwoStacks(10)
ts.push1(5)
ts.push1(15)
ts.push2(10)
ts.push2(20)

print("Popped from Stack 1:", ts.pop1())
print("Popped from Stack 2:", ts.pop2())
```

---

## Sample Output

```
Popped from Stack 1: 15
Popped from Stack 2: 20
```

---

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| push1 / push2 | O(1) | O(1) |
| pop1 / pop2 | O(1) | O(1) |
| Overall | — | O(n) |

> **Space efficient:** Both stacks share the same array. Space is only wasted if one stack uses much more than the other.

---
