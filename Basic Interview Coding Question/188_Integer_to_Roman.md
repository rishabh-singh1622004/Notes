# 188 - Integer to Roman Number

## Problem

Given an integer, convert it to its Roman numeral representation.

**Roman Numeral Values:**

| Value | Symbol |
|-------|--------|
| 1000 | M |
| 900 | CM |
| 500 | D |
| 400 | CD |
| 100 | C |
| 90 | XC |
| 50 | L |
| 40 | XL |
| 10 | X |
| 9 | IX |
| 5 | V |
| 4 | IV |
| 1 | I |

**Example:**
- Input: `1994`
- Output: `MCMXCIV`

---

## Logic

1. Create a list of values and their corresponding Roman symbols in descending order.
2. For each value, while the number is greater than or equal to that value:
   - Append the symbol to the result.
   - Subtract the value from the number.
3. Repeat until the number becomes 0.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

void intToRoman(int num, char result[]) {
    int values[] = {1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1};
    char *symbols[] = {"M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"};

    result[0] = '\0';
    for (int i = 0; i < 13; i++) {
        while (num >= values[i]) {
            strcat(result, symbols[i]);
            num -= values[i];
        }
    }
}

int main() {
    int num;
    char result[50];

    printf("Enter an integer: ");
    scanf("%d", &num);

    intToRoman(num, result);
    printf("Roman numeral: %s\n", result);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
#include <vector>
using namespace std;

string intToRoman(int num) {
    vector<pair<int, string>> table = {
        {1000, "M"}, {900, "CM"}, {500, "D"}, {400, "CD"},
        {100, "C"}, {90, "XC"}, {50, "L"}, {40, "XL"},
        {10, "X"}, {9, "IX"}, {5, "V"}, {4, "IV"}, {1, "I"}
    };

    string result = "";
    for (auto &[value, symbol] : table) {
        while (num >= value) {
            result += symbol;
            num -= value;
        }
    }
    return result;
}

int main() {
    int num;
    cout << "Enter an integer: ";
    cin >> num;

    cout << "Roman numeral: " << intToRoman(num) << endl;
    return 0;
}
```

### Python

```python
def int_to_roman(num):
    table = [
        (1000, "M"), (900, "CM"), (500, "D"), (400, "CD"),
        (100, "C"), (90, "XC"), (50, "L"), (40, "XL"),
        (10, "X"), (9, "IX"), (5, "V"), (4, "IV"), (1, "I")
    ]

    result = ""
    for value, symbol in table:
        while num >= value:
            result += symbol
            num -= value
    return result

num = int(input("Enter an integer: "))
print("Roman numeral:", int_to_roman(num))
```

---

## Sample Output

```
Enter an integer: 1994
Roman numeral: MCMXCIV

Enter an integer: 58
Roman numeral: LVIII

Enter an integer: 3549
Roman numeral: MMMDXLIX
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(1) | O(1) |

- The number of iterations is bounded (max ~15 for value 3999), so it's effectively constant time.
- Valid range: 1 to 3999.

---

[⬅ Back to Index](0-index.md)
