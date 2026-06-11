# 180 - Generate Random Numbers

## Problem

Generate random numbers within a given range.

**Example:**
- Input: Range `1` to `100`, Count `5`
- Output: `42 17 85 3 61` (varies each run)

---

## Logic

1. Seed the random number generator (for C/C++).
2. Use the language's random library to generate numbers in the desired range.
3. Print the required count of random numbers.

---

## Code

### C

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    int low, high, count;

    printf("Enter lower bound: ");
    scanf("%d", &low);
    printf("Enter upper bound: ");
    scanf("%d", &high);
    printf("How many random numbers: ");
    scanf("%d", &count);

    srand(time(0));

    printf("Random numbers: ");
    for (int i = 0; i < count; i++) {
        printf("%d ", low + rand() % (high - low + 1));
    }
    printf("\n");

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;

int main() {
    int low, high, count;

    cout << "Enter lower bound: ";
    cin >> low;
    cout << "Enter upper bound: ";
    cin >> high;
    cout << "How many random numbers: ";
    cin >> count;

    srand(time(0));

    cout << "Random numbers: ";
    for (int i = 0; i < count; i++) {
        cout << low + rand() % (high - low + 1) << " ";
    }
    cout << endl;

    return 0;
}
```

### Python

```python
import random

low = int(input("Enter lower bound: "))
high = int(input("Enter upper bound: "))
count = int(input("How many random numbers: "))

print("Random numbers:", end=" ")
for _ in range(count):
    print(random.randint(low, high), end=" ")
print()
```

---

## Sample Output

```
Enter lower bound: 1
Enter upper bound: 100
How many random numbers: 5
Random numbers: 42 17 85 3 61
```

> Note: Output will vary on each run since the numbers are random.

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

Where `n` = count of random numbers to generate.

---

[⬅ Back to Index](0-index.md)
