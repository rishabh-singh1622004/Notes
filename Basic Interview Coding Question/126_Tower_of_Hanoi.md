# 126 – Tower of Hanoi

## Problem

Solve the Tower of Hanoi puzzle for `n` disks.

**Rules:**
1. Only one disk can be moved at a time.
2. A larger disk cannot be placed on top of a smaller disk.
3. Move all disks from the **source** rod to the **destination** rod using an **auxiliary** rod.

**Example:**
```
Input: n = 3
Output:
  Move disk 1 from A to C
  Move disk 2 from A to B
  Move disk 1 from C to B
  Move disk 3 from A to C
  Move disk 1 from B to A
  Move disk 2 from B to C
  Move disk 1 from A to C
```

---

## Logic

1. **Base case:** If `n == 1`, move the disk directly from source to destination.
2. **Recursive case (3 steps):**
   - Move `n-1` disks from **source** to **auxiliary** (using destination as helper).
   - Move the nth (largest) disk from **source** to **destination**.
   - Move `n-1` disks from **auxiliary** to **destination** (using source as helper).

### How it works (n = 3):

```
hanoi(3, A, C, B)
  hanoi(2, A, B, C)         — move top 2 from A to B
    hanoi(1, A, C, B)       — move disk 1: A → C
    move disk 2: A → B
    hanoi(1, C, B, A)       — move disk 1: C → B
  move disk 3: A → C        — move largest disk
  hanoi(2, B, C, A)         — move top 2 from B to C
    hanoi(1, B, A, C)       — move disk 1: B → A
    move disk 2: B → C
    hanoi(1, A, C, B)       — move disk 1: A → C
```

---

## Code

### C

```c
#include <stdio.h>

void hanoi(int n, char source, char dest, char aux) {
    if (n == 1) {
        printf("Move disk 1 from %c to %c\n", source, dest);
        return;
    }
    hanoi(n - 1, source, aux, dest);
    printf("Move disk %d from %c to %c\n", n, source, dest);
    hanoi(n - 1, aux, dest, source);
}

int main() {
    int n;
    printf("Enter number of disks: ");
    scanf("%d", &n);
    hanoi(n, 'A', 'C', 'B');
    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

void hanoi(int n, char source, char dest, char aux) {
    if (n == 1) {
        cout << "Move disk 1 from " << source << " to " << dest << endl;
        return;
    }
    hanoi(n - 1, source, aux, dest);
    cout << "Move disk " << n << " from " << source << " to " << dest << endl;
    hanoi(n - 1, aux, dest, source);
}

int main() {
    int n;
    cout << "Enter number of disks: ";
    cin >> n;
    hanoi(n, 'A', 'C', 'B');
    return 0;
}
```

### Python

```python
def hanoi(n, source, dest, aux):
    if n == 1:
        print(f"Move disk 1 from {source} to {dest}")
        return
    hanoi(n - 1, source, aux, dest)
    print(f"Move disk {n} from {source} to {dest}")
    hanoi(n - 1, aux, dest, source)

n = int(input("Enter number of disks: "))
hanoi(n, 'A', 'C', 'B')
```

---

## Sample Output

```
Enter number of disks: 3
Move disk 1 from A to C
Move disk 2 from A to B
Move disk 1 from C to B
Move disk 3 from A to C
Move disk 1 from B to A
Move disk 2 from B to C
Move disk 1 from A to C
```

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time | O(2^n - 1) — total moves required |
| Space | O(n) — recursion stack depth |

> **Total moves** for n disks = `2^n - 1`. For 3 disks = 7 moves, for 4 disks = 15 moves.
