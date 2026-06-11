# 023 - Sort Characters of a String

## Problem

Sort all characters of a string in alphabetical (ascending) order.

**Example:**
- Input: `programming`
- Output: `aggimmnoprr`

---

## Logic

1. Convert the string into an array of characters.
2. Sort the characters using any simple sorting method (like bubble sort or built-in sort).
3. Join and print the sorted characters.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

void sortString(char str[]) {
    int n = strlen(str);

    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (str[j] > str[j + 1]) {
                char temp = str[j];
                str[j] = str[j + 1];
                str[j + 1] = temp;
            }
        }
    }
}

int main() {
    char str[200];
    printf("Enter a string: ");
    scanf("%s", str);

    sortString(str);
    printf("Sorted string: %s\n", str);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
#include <algorithm>
using namespace std;

int main() {
    string str;
    cout << "Enter a string: ";
    cin >> str;

    sort(str.begin(), str.end());
    cout << "Sorted string: " << str << endl;

    return 0;
}
```

### Python

```python
str_input = input("Enter a string: ")
sorted_str = ''.join(sorted(str_input))
print("Sorted string:", sorted_str)
```

---

## Sample Output

```
Enter a string: programming
Sorted string: aggimmnoprr
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| C (Bubble Sort) | O(n²) | O(1) |
| C++ (std::sort) | O(n log n) | O(1) |
| Python (sorted) | O(n log n) | O(n) |

---

[⬅ Back to Index](README.md)
