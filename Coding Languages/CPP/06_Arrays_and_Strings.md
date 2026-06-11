# Chapter 06 — Arrays & Strings

## What is an Array?

An **array** is a collection of elements of the **same data type**, stored in **contiguous memory**. Instead of creating 100 separate variables, you use one array.

```mermaid
flowchart LR
    subgraph "Array: numbers (size 5)"
        A["[0]\n10"] --- B["[1]\n20"] --- C["[2]\n30"] --- D["[3]\n40"] --- E["[4]\n50"]
    end
```

> **Key Point:** Array indexing starts at **0**, not 1.

---

## 1. Declaring & Initializing Arrays

```cpp
#include <iostream>
using namespace std;

int main() {
    // Method 1: Declare and initialize
    int numbers[5] = {10, 20, 30, 40, 50};

    // Method 2: Declare then assign
    int marks[3];
    marks[0] = 85;
    marks[1] = 90;
    marks[2] = 78;

    // Method 3: Partial initialization (rest filled with 0)
    int arr[5] = {1, 2};  // arr = {1, 2, 0, 0, 0}

    // Method 4: Let compiler determine size
    int nums[] = {5, 10, 15};  // size is 3

    // Accessing elements
    cout << "First element: " << numbers[0] << endl;    // 10
    cout << "Third element: " << numbers[2] << endl;    // 30

    return 0;
}
```

---

## 2. Looping Through Arrays

### Using `for` loop

```cpp
#include <iostream>
using namespace std;

int main() {
    int numbers[] = {10, 20, 30, 40, 50};
    int size = sizeof(numbers) / sizeof(numbers[0]);  // calculate size

    for (int i = 0; i < size; i++) {
        cout << "numbers[" << i << "] = " << numbers[i] << endl;
    }

    return 0;
}
```

### Using Range-Based `for` Loop

```cpp
int numbers[] = {10, 20, 30, 40, 50};

for (int num : numbers) {
    cout << num << " ";
}
// Output: 10 20 30 40 50
```

---

## 3. Common Array Operations

### Find Sum and Average

```cpp
#include <iostream>
using namespace std;

int main() {
    int marks[] = {85, 90, 78, 92, 88};
    int size = 5;
    int sum = 0;

    for (int i = 0; i < size; i++) {
        sum += marks[i];
    }

    double average = (double)sum / size;
    cout << "Sum = " << sum << endl;           // 433
    cout << "Average = " << average << endl;   // 86.6

    return 0;
}
```

### Find Maximum and Minimum

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {34, 12, 89, 45, 67};
    int size = 5;

    int maxVal = arr[0];
    int minVal = arr[0];

    for (int i = 1; i < size; i++) {
        if (arr[i] > maxVal) maxVal = arr[i];
        if (arr[i] < minVal) minVal = arr[i];
    }

    cout << "Max = " << maxVal << endl;  // 89
    cout << "Min = " << minVal << endl;  // 12

    return 0;
}
```

### Reverse an Array

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int size = 5;

    // Swap from both ends
    for (int i = 0; i < size / 2; i++) {
        int temp = arr[i];
        arr[i] = arr[size - 1 - i];
        arr[size - 1 - i] = temp;
    }

    for (int num : arr) cout << num << " ";
    // Output: 5 4 3 2 1

    return 0;
}
```

---

## 4. Passing Arrays to Functions

Arrays are always passed **by reference** (by pointer) — the function works on the original array, not a copy.

```cpp
#include <iostream>
using namespace std;

void printArray(int arr[], int size) {
    for (int i = 0; i < size; i++) {
        cout << arr[i] << " ";
    }
    cout << endl;
}

int findSum(int arr[], int size) {
    int sum = 0;
    for (int i = 0; i < size; i++) {
        sum += arr[i];
    }
    return sum;
}

int main() {
    int numbers[] = {10, 20, 30, 40, 50};
    int size = 5;

    printArray(numbers, size);
    cout << "Sum = " << findSum(numbers, size) << endl;

    return 0;
}
```

> **Important:** You must pass the **size** separately — the function can't determine it from the pointer.

---

## 5. Multidimensional Arrays (2D Arrays)

A 2D array is like a **table** with rows and columns.

```mermaid
flowchart TD
    subgraph "2D Array matrix[3][3]"
        R0["Row 0: | 1 | 2 | 3 |"]
        R1["Row 1: | 4 | 5 | 6 |"]
        R2["Row 2: | 7 | 8 | 9 |"]
    end
```

```cpp
#include <iostream>
using namespace std;

int main() {
    // Declare a 3x3 matrix
    int matrix[3][3] = {
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9}
    };

    // Access an element
    cout << "matrix[1][2] = " << matrix[1][2] << endl;  // 6

    // Print entire matrix
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            cout << matrix[i][j] << "\t";
        }
        cout << endl;
    }

    return 0;
}
```

**Output:**
```
matrix[1][2] = 6
1	2	3
4	5	6
7	8	9
```

---

## 6. Sorting an Array (Bubble Sort)

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {64, 34, 25, 12, 22};
    int size = 5;

    // Bubble Sort
    for (int i = 0; i < size - 1; i++) {
        for (int j = 0; j < size - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                // Swap
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }

    cout << "Sorted: ";
    for (int num : arr) cout << num << " ";
    // Output: 12 22 25 34 64

    return 0;
}
```

---

## 7. C-Style Strings (Character Arrays)

In C++, strings can be stored as **character arrays** (C-style) or using the `string` class.

```cpp
#include <iostream>
#include <cstring>   // for C-style string functions
using namespace std;

int main() {
    // C-style string (null-terminated character array)
    char name[] = "Hello";
    // Stored as: 'H' 'e' 'l' 'l' 'o' '\0'

    cout << name << endl;
    cout << "Length: " << strlen(name) << endl;  // 5

    return 0;
}
```

### Common C-String Functions (`<cstring>`)

| Function | Purpose | Example |
|----------|---------|---------|
| `strlen(s)` | Length of string | `strlen("Hello")` → 5 |
| `strcpy(dest, src)` | Copy string | `strcpy(a, b)` |
| `strcat(dest, src)` | Concatenate strings | `strcat(a, b)` |
| `strcmp(s1, s2)` | Compare strings | Returns 0 if equal |

---

## 8. C++ `string` Class (Recommended)

The `string` class is **easier and safer** than C-style strings.

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s1 = "Hello";
    string s2 = "World";

    // Concatenation
    string s3 = s1 + " " + s2;
    cout << s3 << endl;   // Hello World

    // Length
    cout << "Length: " << s3.length() << endl;   // 11

    // Access characters
    cout << "First char: " << s3[0] << endl;    // H
    cout << "Last char: " << s3[s3.length() - 1] << endl;  // d

    // Substring
    cout << "Substr: " << s3.substr(0, 5) << endl;  // Hello

    // Find
    int pos = s3.find("World");
    cout << "Found at: " << pos << endl;   // 6

    // Compare
    if (s1 == s2) cout << "Equal" << endl;
    else cout << "Not equal" << endl;   // Not equal

    return 0;
}
```

---

## 9. Useful `string` Methods

| Method | Description | Example |
|--------|-------------|---------|
| `s.length()` / `s.size()` | Number of characters | `"Hello".length()` → 5 |
| `s[i]` / `s.at(i)` | Access character at index i | `s[0]` → `'H'` |
| `s + t` | Concatenation | `"Hi" + " there"` |
| `s.substr(pos, len)` | Extract substring | `s.substr(0, 3)` |
| `s.find(str)` | Find first occurrence | Returns index or `string::npos` |
| `s.replace(pos, len, str)` | Replace part of string | |
| `s.insert(pos, str)` | Insert at position | |
| `s.erase(pos, len)` | Remove characters | |
| `s.empty()` | Check if empty | Returns `true`/`false` |
| `s.clear()` | Remove all characters | |
| `s.push_back(ch)` | Add char at end | |
| `s.pop_back()` | Remove last char | |

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "Hello, World!";

    // Replace
    s.replace(7, 5, "C++");
    cout << s << endl;   // Hello, C++!

    // Insert
    s.insert(5, " Beautiful");
    cout << s << endl;   // Hello Beautiful, C++!

    // Erase
    s.erase(5, 10);
    cout << s << endl;   // Hello, C++!

    // Check if empty
    string empty_str;
    cout << "Empty? " << empty_str.empty() << endl;  // 1 (true)

    return 0;
}
```

---

## 10. String Input

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string word, line;

    // cin reads one word (stops at space)
    cout << "Enter a word: ";
    cin >> word;
    cout << "Word: " << word << endl;

    cin.ignore();  // clear leftover newline

    // getline reads entire line (including spaces)
    cout << "Enter a sentence: ";
    getline(cin, line);
    cout << "Line: " << line << endl;

    return 0;
}
```

---

## 11. Iterating Over a String

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "Hello";

    // Method 1: Index-based
    for (int i = 0; i < s.length(); i++) {
        cout << s[i] << " ";
    }
    cout << endl;

    // Method 2: Range-based
    for (char c : s) {
        cout << c << " ";
    }
    cout << endl;

    return 0;
}
```

**Output:**
```
H e l l o
H e l l o
```

---

## 12. Converting Between Strings and Numbers

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    // String to number
    string numStr = "42";
    int num = stoi(numStr);         // string to int
    double d = stod("3.14");        // string to double

    cout << num + 8 << endl;        // 50
    cout << d + 1.0 << endl;        // 4.14

    // Number to string
    int x = 100;
    string s = to_string(x);
    cout << "String: " << s << endl;  // "100"

    return 0;
}
```

| Function | Converts |
|----------|----------|
| `stoi(s)` | string → int |
| `stol(s)` | string → long |
| `stof(s)` | string → float |
| `stod(s)` | string → double |
| `to_string(n)` | number → string |

---

## Practice Exercises

1. Write a program to **search for an element** in an array (linear search).
2. **Rotate an array** to the left by one position.
3. Write a program to count **vowels and consonants** in a string.
4. Check if a string is a **palindrome** (reads the same forwards and backwards).
5. Write a program to **add two matrices** (2D arrays).
6. **Sort a string** alphabetically.
7. Remove all **duplicate characters** from a string.

---

[⬅️ Previous: Functions](05_Functions.md) | [Next: Pointers & References ➡️](07_Pointers_and_References.md)
