# 154 - Generate Binary Numbers 1 to N Using Queue

## Problem

Given a number `N`, generate and print binary representations of numbers from 1 to N using a queue.

**Example:**
```
Input: N = 5
Output: 1, 10, 11, 100, 101
```

---

## Logic

1. Start by enqueuing `"1"` into the queue.
2. For each number from 1 to N:
   - Dequeue the front string → this is the current binary number.
   - Print it.
   - Enqueue `front + "0"` (next even-like binary).
   - Enqueue `front + "1"` (next odd-like binary).

> This builds the binary tree level by level using BFS.

**How it works:**
```
Queue: "1"
Dequeue "1"  → Print, Enqueue "10", "11"
Dequeue "10" → Print, Enqueue "100", "101"
Dequeue "11" → Print, Enqueue "110", "111"
...
```

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>
#define MAX 100

char queue[MAX][32];
int front = 0, rear = -1, count = 0;

void enqueue(char* s) {
    strcpy(queue[++rear], s);
    count++;
}

char* dequeue() {
    count--;
    return queue[front++];
}

int isEmpty() {
    return count == 0;
}

void generateBinary(int n) {
    enqueue("1");

    for (int i = 0; i < n; i++) {
        char* curr = dequeue();
        printf("%s\n", curr);

        char s0[32], s1[32];
        sprintf(s0, "%s0", curr);
        sprintf(s1, "%s1", curr);

        enqueue(s0);
        enqueue(s1);
    }
}

int main() {
    int n;
    printf("Enter N: ");
    scanf("%d", &n);

    printf("Binary numbers from 1 to %d:\n", n);
    generateBinary(n);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <queue>
#include <string>
using namespace std;

void generateBinary(int n) {
    queue<string> q;
    q.push("1");

    for (int i = 0; i < n; i++) {
        string curr = q.front();
        q.pop();

        cout << curr << endl;

        q.push(curr + "0");
        q.push(curr + "1");
    }
}

int main() {
    int n;
    cout << "Enter N: ";
    cin >> n;

    cout << "Binary numbers from 1 to " << n << ":" << endl;
    generateBinary(n);

    return 0;
}
```

### Python

```python
from collections import deque

def generate_binary(n):
    q = deque()
    q.append("1")

    for _ in range(n):
        curr = q.popleft()
        print(curr)

        q.append(curr + "0")
        q.append(curr + "1")


n = int(input("Enter N: "))
print(f"Binary numbers from 1 to {n}:")
generate_binary(n)
```

---

## Sample Output

```
Enter N: 5
Binary numbers from 1 to 5:
1
10
11
100
101
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(n) |

> Each number is generated in O(1) by appending "0" or "1" to an existing string. The queue holds at most ~2n strings.

---

[⬅ Back to Index](0-index.md)
