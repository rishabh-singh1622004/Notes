# 187 - Roman Number to Integer

## Problem

Given a Roman numeral string, convert it to its integer value.

**Roman Numeral Values:**

| Symbol | Value |
|--------|-------|
| I | 1 |
| V | 5 |
| X | 10 |
| L | 50 |
| C | 100 |
| D | 500 |
| M | 1000 |

**Example:**
- Input: `MCMXCIV`
- Output: `1994`

---

## Logic

1. Traverse the Roman string from left to right.
2. If the current value is less than the next value, subtract it (e.g., IV = 4).
3. Otherwise, add it to the result.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

int romanValue(char ch) {
    switch (ch) {
        case 'I': return 1;
        case 'V': return 5;
        case 'X': return 10;
        case 'L': return 50;
        case 'C': return 100;
        case 'D': return 500;
        case 'M': return 1000;
        default:  return 0;
    }
}

int romanToInt(char roman[]) {
    int result = 0;
    int len = strlen(roman);

    for (int i = 0; i < len; i++) {
        if (i + 1 < len && romanValue(roman[i]) < romanValue(roman[i + 1]))
            result -= romanValue(roman[i]);
        else
            result += romanValue(roman[i]);
    }
    return result;
}

int main() {
    char roman[20];
    printf("Enter Roman numeral: ");
    scanf("%s", roman);

    printf("Integer value: %d\n", romanToInt(roman));
    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <unordered_map>
#include <string>
using namespace std;

int romanToInt(string s) {
    unordered_map<char, int> val = {
        {'I', 1}, {'V', 5}, {'X', 10}, {'L', 50},
        {'C', 100}, {'D', 500}, {'M', 1000}
    };

    int result = 0;
    for (int i = 0; i < s.size(); i++) {
        if (i + 1 < s.size() && val[s[i]] < val[s[i + 1]])
            result -= val[s[i]];
        else
            result += val[s[i]];
    }
    return result;
}

int main() {
    string roman;
    cout << "Enter Roman numeral: ";
    cin >> roman;

    cout << "Integer value: " << romanToInt(roman) << endl;
    return 0;
}
```

### Python

```python
def roman_to_int(s):
    val = {'I': 1, 'V': 5, 'X': 10, 'L': 50,
           'C': 100, 'D': 500, 'M': 1000}

    result = 0
    for i in range(len(s)):
        if i + 1 < len(s) and val[s[i]] < val[s[i + 1]]:
            result -= val[s[i]]
        else:
            result += val[s[i]]
    return result

roman = input("Enter Roman numeral: ")
print("Integer value:", roman_to_int(roman))
```

---

## Sample Output

```
Enter Roman numeral: MCMXCIV
Integer value: 1994

Enter Roman numeral: XIV
Integer value: 14

Enter Roman numeral: IX
Integer value: 9
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n) | O(1) |

Where `n` = length of the Roman numeral string.

---

[⬅ Back to Index](0-index.md)
