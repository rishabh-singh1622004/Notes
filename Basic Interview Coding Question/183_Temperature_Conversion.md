# 183 - Temperature Conversion (Celsius / Fahrenheit)

## Problem

Convert temperature from Celsius to Fahrenheit and vice versa.

**Formulas:**
- Celsius to Fahrenheit: `F = (C × 9/5) + 32`
- Fahrenheit to Celsius: `C = (F - 32) × 5/9`

**Example:**
- Input: `37°C`
- Output: `98.60°F`

---

## Logic

1. Take the temperature and the unit as input.
2. Apply the appropriate conversion formula.
3. Display the result.

---

## Code

### C

```c
#include <stdio.h>

int main() {
    double temp;
    char unit;

    printf("Enter temperature (e.g. 37 C or 98.6 F): ");
    scanf("%lf %c", &temp, &unit);

    if (unit == 'C' || unit == 'c') {
        double f = (temp * 9.0 / 5.0) + 32;
        printf("%.2f°C = %.2f°F\n", temp, f);
    } else if (unit == 'F' || unit == 'f') {
        double c = (temp - 32) * 5.0 / 9.0;
        printf("%.2f°F = %.2f°C\n", temp, c);
    } else {
        printf("Invalid unit. Use C or F.\n");
    }

    return 0;
}
```

### C++

```cpp
#include <iostream>
using namespace std;

int main() {
    double temp;
    char unit;

    cout << "Enter temperature (e.g. 37 C or 98.6 F): ";
    cin >> temp >> unit;

    if (unit == 'C' || unit == 'c') {
        double f = (temp * 9.0 / 5.0) + 32;
        cout << temp << "°C = " << f << "°F" << endl;
    } else if (unit == 'F' || unit == 'f') {
        double c = (temp - 32) * 5.0 / 9.0;
        cout << temp << "°F = " << c << "°C" << endl;
    } else {
        cout << "Invalid unit. Use C or F." << endl;
    }

    return 0;
}
```

### Python

```python
temp = float(input("Enter temperature: "))
unit = input("Enter unit (C/F): ").strip().upper()

if unit == 'C':
    f = (temp * 9 / 5) + 32
    print(f"{temp}°C = {f:.2f}°F")
elif unit == 'F':
    c = (temp - 32) * 5 / 9
    print(f"{temp}°F = {c:.2f}°C")
else:
    print("Invalid unit. Use C or F.")
```

---

## Sample Output

```
Enter temperature: 37
Enter unit (C/F): C
37.0°C = 98.60°F

Enter temperature: 98.6
Enter unit (C/F): F
98.6°F = 37.00°C
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) | O(1) |

---

[⬅ Back to Index](0-index.md)
