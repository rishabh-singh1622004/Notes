# 163 - Toggle a Specific Bit

## Problem

Toggle (flip) the **kth bit** of a given number.  
If the bit is `1`, make it `0`. If it's `0`, make it `1`.

**Example:**
- Input: `n = 13` (binary: `1101`), `k = 1` (0-indexed from right)
  - Bit at position 1 is `0` → toggle to `1`
  - Output: `15` (binary: `1111`)

- Input: `n = 13`, `k = 2`
  - Bit at position 2 is `1` → toggle to `0`
  - Output: `9` (binary: `1001`)

---

## Logic

Use **XOR** with a mask that has only the kth bit set:

```
mask = 1 << k

result = n ^ mask
```

XOR rules:
- `1 ^ 1 = 0` (bit was 1 → becomes 0)
- `0 ^ 1 = 1` (bit was 0 → becomes 1)
- Other bits `^ 0 = unchanged`

**Example:** `n = 13 (1101)`, `k = 1`

```
n    = 1101
mask = 0010  (1 << 1)
XOR  = 1111  → 15
```

---

## Code

### C

```c
#include <stdio.h>

int toggleBit(int n, int k) {
    return n ^ (1 << k);
}

int main() {
    int n, k;
    printf("Enter number: ");
    scanf("%d", &n);
    printf("Enter bit position (0-indexed): ");
    scanf("%d", &k);

    int result = toggleBit(n, k);
    printf("After toggling bit %d: %d\n", k, result);

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int toggleBit(int n, int k) {
    return n ^ (1 << k);
}

int main() {
    int n, k;
    cout << "Enter number: ";
    cin >> n;
    cout << "Enter bit position (0-indexed): ";
    cin >> k;

    cout << "After toggling bit " << k << ": " << toggleBit(n, k) << endl;

    return 0;
}
```

### Python

```python
def toggle_bit(n, k):
    return n ^ (1 << k)

n = int(input("Enter number: "))
k = int(input("Enter bit position (0-indexed): "))

print(f"After toggling bit {k}: {toggle_bit(n, k)}")
```

---

## Sample Output

```
Enter number: 13
Enter bit position (0-indexed): 1
After toggling bit 1: 15
```

```
Enter number: 13
Enter bit position (0-indexed): 2
After toggling bit 2: 9
```

---

## Quick Reference: Bit Operations

| Operation | Formula |
|-----------|---------|
| Set bit   | `n \| (1 << k)` |
| Clear bit | `n & ~(1 << k)` |
| Toggle bit| `n ^ (1 << k)` |
| Check bit | `n & (1 << k)` |

---

## Complexity

| Aspect | Value |
|--------|-------|
| Time   | O(1)  |
| Space  | O(1)  |

---

[⬅ Back to Index](0-index.md)
