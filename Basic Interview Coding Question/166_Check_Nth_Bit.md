# 166 - Check if Nth Bit is Set

## Problem

Check whether the **Nth bit** (0-indexed from right) of a given number is **set (1)** or **not set (0)**.

**Example:**
- Input: `n = 13` (binary: `1101`), `k = 2` → Output: `Set` (bit 2 is 1)
- Input: `n = 13`, `k = 1` → Output: `Not Set` (bit 1 is 0)

---

## Logic

Use **AND** with a mask that has only the kth bit set:

```
mask = 1 << k

if (n & mask) != 0 → bit is SET
else              → bit is NOT SET
```

**Example:** `n = 13 (1101)`, `k = 2`

```
n    = 1101
mask = 0100  (1 << 2)
AND  = 0100  → non-zero → Bit is SET
```

**Example:** `n = 13`, `k = 1`

```
n    = 1101
mask = 0010  (1 << 1)
AND  = 0000  → zero → Bit is NOT SET
```

---

## Code

### C

```c
#include <stdio.h>

int isNthBitSet(int n, int k) {
    return (n & (1 << k)) != 0;
}

int main() {
    int n, k;
    printf("Enter number: ");
    scanf("%d", &n);
    printf("Enter bit position (0-indexed): ");
    scanf("%d", &k);

    if (isNthBitSet(n, k))
        printf("Bit %d is SET\n", k);
    else
        printf("Bit %d is NOT SET\n", k);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

bool isNthBitSet(int n, int k) {
    return (n & (1 << k)) != 0;
}

int main() {
    int n, k;
    cout << "Enter number: ";
    cin >> n;
    cout << "Enter bit position (0-indexed): ";
    cin >> k;

    if (isNthBitSet(n, k))
        cout << "Bit " << k << " is SET" << endl;
    else
        cout << "Bit " << k << " is NOT SET" << endl;

    return 0;
}
```

### Python

```python
def is_nth_bit_set(n, k):
    return (n & (1 << k)) != 0

n = int(input("Enter number: "))
k = int(input("Enter bit position (0-indexed): "))

if is_nth_bit_set(n, k):
    print(f"Bit {k} is SET")
else:
    print(f"Bit {k} is NOT SET")
```

---

## Sample Output

```
Enter number: 13
Enter bit position (0-indexed): 2
Bit 2 is SET
```

```
Enter number: 13
Enter bit position (0-indexed): 1
Bit 1 is NOT SET
```

---

## Alternative Method: Right Shift

Instead of left-shifting the mask, right-shift the number:

```python
def is_nth_bit_set(n, k):
    return (n >> k) & 1
```

Both approaches are equivalent and O(1).

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time   | O(1)  |
| Space  | O(1)  |

---

[⬅ Back to Index](0-index.md)
