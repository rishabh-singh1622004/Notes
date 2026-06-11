# 185 - Print All Permutations of a String

## Problem

Given a string, print all possible permutations of its characters.

**Example:**
- Input: `ABC`
- Output: `ABC ACB BAC BCA CAB CBA`

---

## Logic (Backtracking)

1. Fix one character at a position.
2. Recursively permute the remaining characters.
3. Swap back (backtrack) to try the next character at that position.

---

## Code

### C

```c
#include <stdio.h>
#include <string.h>

void swap(char *a, char *b) {
    char temp = *a;
    *a = *b;
    *b = temp;
}

void permute(char str[], int left, int right) {
    if (left == right) {
        printf("%s\n", str);
        return;
    }
    for (int i = left; i <= right; i++) {
        swap(&str[left], &str[i]);
        permute(str, left + 1, right);
        swap(&str[left], &str[i]);  // backtrack
    }
}

int main() {
    char str[20];
    printf("Enter a string: ");
    scanf("%s", str);

    printf("Permutations:\n");
    permute(str, 0, strlen(str) - 1);

    return 0;
}
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

void permute(string str, int left, int right) {
    if (left == right) {
        cout << str << endl;
        return;
    }
    for (int i = left; i <= right; i++) {
        swap(str[left], str[i]);
        permute(str, left + 1, right);
        swap(str[left], str[i]);  // backtrack
    }
}

int main() {
    string str;
    cout << "Enter a string: ";
    cin >> str;

    cout << "Permutations:" << endl;
    permute(str, 0, str.length() - 1);

    return 0;
}
```

### Python

```python
def permute(s, left, right):
    if left == right:
        print("".join(s))
        return
    for i in range(left, right + 1):
        s[left], s[i] = s[i], s[left]
        permute(s, left + 1, right)
        s[left], s[i] = s[i], s[left]  # backtrack

string = input("Enter a string: ")
print("Permutations:")
permute(list(string), 0, len(string) - 1)
```

---

## Sample Output

```
Enter a string: ABC
Permutations:
ABC
ACB
BAC
BCA
CBA
CAB
```

---

## Complexity

| | Time | Space |
|---|------|-------|
| All | O(n × n!) | O(n) |

- There are `n!` permutations, and printing each takes O(n).
- Space O(n) for recursion stack depth.

---

[⬅ Back to Index](0-index.md)
