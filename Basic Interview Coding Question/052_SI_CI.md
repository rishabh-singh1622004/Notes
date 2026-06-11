# 052 - Simple Interest and Compound Interest

## Problem

Calculate Simple Interest (SI) and Compound Interest (CI) given principal, rate, and time.

**Formulas:**
- **SI** = (P × R × T) / 100
- **CI** = P × (1 + R/100)^T - P

**Example:**
- Input: P = 1000, R = 5%, T = 2 years
- SI = 100
- CI = 102.5

---

## Logic

1. Take principal (P), rate (R), and time (T) as input.
2. Apply the formulas directly.

---

## Code

### C

```c
#include <stdio.h>
#include <math.h>

int main() {
    float P, R, T;

    printf("Enter Principal: ");
    scanf("%f", &P);
    printf("Enter Rate (%%): ");
    scanf("%f", &R);
    printf("Enter Time (years): ");
    scanf("%f", &T);

    float SI = (P * R * T) / 100;
    float CI = P * pow(1 + R / 100, T) - P;

    printf("Simple Interest = %.2f\n", SI);
    printf("Compound Interest = %.2f\n", CI);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main() {
    float P, R, T;

    cout << "Enter Principal: ";
    cin >> P;
    cout << "Enter Rate (%): ";
    cin >> R;
    cout << "Enter Time (years): ";
    cin >> T;

    float SI = (P * R * T) / 100;
    float CI = P * pow(1 + R / 100, T) - P;

    cout << "Simple Interest = " << SI << endl;
    cout << "Compound Interest = " << CI << endl;

    return 0;
}
```

### Python

```python
P = float(input("Enter Principal: "))
R = float(input("Enter Rate (%): "))
T = float(input("Enter Time (years): "))

SI = (P * R * T) / 100
CI = P * ((1 + R / 100) ** T) - P

print(f"Simple Interest = {SI:.2f}")
print(f"Compound Interest = {CI:.2f}")
```

---

## Sample Output

```
Enter Principal: 1000
Enter Rate (%): 5
Enter Time (years): 2
Simple Interest = 100.00
Compound Interest = 102.50
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) | O(1) |

---

[⬅ Back to Index](README.md)
