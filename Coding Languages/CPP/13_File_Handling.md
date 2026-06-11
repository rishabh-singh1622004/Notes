# Chapter 13 — File Handling

## What is File Handling?

File handling lets you **read from and write to files** on disk. This is how you save data permanently (beyond program execution).

C++ uses three main classes from `<fstream>`:

| Class | Purpose |
|-------|---------|
| `ofstream` | **O**utput **F**ile Stream — write to files |
| `ifstream` | **I**nput **F**ile Stream — read from files |
| `fstream` | **F**ile Stream — both read and write |

```mermaid
flowchart LR
    A["Your Program"] -->|"ofstream\n(write)"| B["File on Disk"]
    B -->|"ifstream\n(read)"| A
```

---

## 1. Writing to a File

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    // Create and open a file for writing
    ofstream file("output.txt");

    if (file.is_open()) {
        file << "Hello, File!" << endl;
        file << "This is line 2." << endl;
        file << "Number: " << 42 << endl;

        file.close();   // always close the file!
        cout << "File written successfully!" << endl;
    } else {
        cout << "Failed to open file!" << endl;
    }

    return 0;
}
```

**File `output.txt` will contain:**
```
Hello, File!
This is line 2.
Number: 42
```

---

## 2. Reading from a File

### Read Line by Line

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main() {
    ifstream file("output.txt");

    if (file.is_open()) {
        string line;

        while (getline(file, line)) {
            cout << line << endl;
        }

        file.close();
    } else {
        cout << "File not found!" << endl;
    }

    return 0;
}
```

### Read Word by Word

```cpp
ifstream file("output.txt");
string word;

while (file >> word) {
    cout << word << endl;   // prints each word on a new line
}
```

### Read Character by Character

```cpp
ifstream file("output.txt");
char ch;

while (file.get(ch)) {
    cout << ch;   // prints each character
}
```

---

## 3. File Open Modes

| Mode | Description |
|------|-------------|
| `ios::in` | Open for reading (default for `ifstream`) |
| `ios::out` | Open for writing (default for `ofstream`) |
| `ios::app` | **Append** — write at end of file |
| `ios::trunc` | **Truncate** — clear file before writing (default with `out`) |
| `ios::binary` | Open in binary mode |
| `ios::ate` | Open and move to **end** of file |

### Combine modes with `|`

```cpp
// Append to file (don't erase existing content)
ofstream file("log.txt", ios::app);
file << "New log entry" << endl;
file.close();

// Read and write
fstream file2("data.txt", ios::in | ios::out);
```

---

## 4. Appending to a File

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    // First, write some content
    ofstream file("log.txt");
    file << "Entry 1" << endl;
    file.close();

    // Now append (don't erase)
    ofstream appendFile("log.txt", ios::app);
    appendFile << "Entry 2" << endl;
    appendFile << "Entry 3" << endl;
    appendFile.close();

    // Read and display
    ifstream readFile("log.txt");
    string line;
    while (getline(readFile, line)) {
        cout << line << endl;
    }
    readFile.close();

    return 0;
}
```

**Output:**
```
Entry 1
Entry 2
Entry 3
```

---

## 5. Checking File Status

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ifstream file("nonexistent.txt");

    if (!file) {   // or: if (file.fail())
        cout << "File does not exist!" << endl;
    }

    if (file.is_open()) {
        cout << "File is open" << endl;
    } else {
        cout << "File is NOT open" << endl;
    }

    return 0;
}
```

| Method | Purpose |
|--------|---------|
| `file.is_open()` | Check if file opened successfully |
| `file.good()` | No errors |
| `file.eof()` | Reached end of file |
| `file.fail()` | A logical error occurred |
| `file.bad()` | A critical read/write error |

---

## 6. Using `fstream` (Read & Write)

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    // Write
    fstream file("data.txt", ios::out);
    file << "Hello" << endl;
    file << "World" << endl;
    file.close();

    // Read
    file.open("data.txt", ios::in);
    string line;
    while (getline(file, line)) {
        cout << line << endl;
    }
    file.close();

    return 0;
}
```

---

## 7. File Position (Seekg / Seekp)

Move the read/write position within a file.

| Method | Purpose |
|--------|---------|
| `seekg(pos)` | Move **read** position (get) |
| `seekp(pos)` | Move **write** position (put) |
| `tellg()` | Get current **read** position |
| `tellp()` | Get current **write** position |

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    // Write some data
    ofstream out("seek_demo.txt");
    out << "ABCDEFGHIJ";
    out.close();

    // Read from specific position
    ifstream in("seek_demo.txt");

    in.seekg(5);   // move to position 5 (0-indexed)
    string rest;
    getline(in, rest);
    cout << "From position 5: " << rest << endl;   // FGHIJ

    in.seekg(0);   // back to beginning
    getline(in, rest);
    cout << "From start: " << rest << endl;   // ABCDEFGHIJ

    in.close();
    return 0;
}
```

### Seek Directions

| Direction | Meaning |
|-----------|---------|
| `ios::beg` | From beginning of file |
| `ios::cur` | From current position |
| `ios::end` | From end of file |

```cpp
in.seekg(0, ios::end);   // go to end
int fileSize = in.tellg();
cout << "File size: " << fileSize << " bytes" << endl;
```

---

## 8. Writing & Reading Structured Data

### Save Student Records

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

struct Student {
    string name;
    int age;
    double gpa;
};

int main() {
    // Write students to file
    ofstream out("students.txt");
    Student students[] = {
        {"Alice", 20, 3.8},
        {"Bob", 22, 3.5},
        {"Charlie", 21, 3.9}
    };

    for (const auto &s : students) {
        out << s.name << " " << s.age << " " << s.gpa << endl;
    }
    out.close();

    // Read students from file
    ifstream in("students.txt");
    string name;
    int age;
    double gpa;

    cout << "--- Student Records ---" << endl;
    while (in >> name >> age >> gpa) {
        cout << "Name: " << name << ", Age: " << age << ", GPA: " << gpa << endl;
    }
    in.close();

    return 0;
}
```

---

## 9. Binary File I/O

For non-text data (images, structs, etc.), use **binary mode**.

```cpp
#include <iostream>
#include <fstream>
using namespace std;

struct Record {
    char name[50];
    int age;
    double salary;
};

int main() {
    // Write binary
    Record r1 = {"Alice", 30, 75000.50};

    ofstream out("record.bin", ios::binary);
    out.write(reinterpret_cast<char*>(&r1), sizeof(Record));
    out.close();

    // Read binary
    Record r2;
    ifstream in("record.bin", ios::binary);
    in.read(reinterpret_cast<char*>(&r2), sizeof(Record));
    in.close();

    cout << "Name: " << r2.name << endl;
    cout << "Age: " << r2.age << endl;
    cout << "Salary: $" << r2.salary << endl;

    return 0;
}
```

**Output:**
```
Name: Alice
Age: 30
Salary: $75000.5
```

---

## 10. Copy a File

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ifstream source("source.txt");
    ofstream dest("copy.txt");

    if (source && dest) {
        dest << source.rdbuf();   // copy entire content
        cout << "File copied!" << endl;
    } else {
        cout << "Error opening files!" << endl;
    }

    source.close();
    dest.close();
    return 0;
}
```

---

## 11. Count Lines, Words, Characters in a File

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main() {
    ifstream file("output.txt");

    int lines = 0, words = 0, chars = 0;
    string line;

    while (getline(file, line)) {
        lines++;
        chars += line.length();

        // Count words in line
        bool inWord = false;
        for (char c : line) {
            if (c == ' ' || c == '\t') {
                inWord = false;
            } else if (!inWord) {
                words++;
                inWord = true;
            }
        }
    }

    cout << "Lines:      " << lines << endl;
    cout << "Words:      " << words << endl;
    cout << "Characters: " << chars << endl;

    file.close();
    return 0;
}
```

---

## Summary

```mermaid
flowchart TD
    A["File Handling"] --> B["ofstream\nWrite"]
    A --> C["ifstream\nRead"]
    A --> D["fstream\nRead + Write"]
    B --> B1["ios::out\nios::app\nios::trunc"]
    C --> C1["getline()\nfile >> var\nfile.get()"]
    D --> D1["seekg / seekp\ntellg / tellp"]
    A --> E["Binary I/O\nwrite() / read()"]
```

---

## Practice Exercises

1. Write a program that saves **5 student names and scores** to a file, then reads and displays them.
2. Create a program to **count vowels** in a text file.
3. Write a **copy program** that copies one file to another character by character.
4. Create a **simple address book** that saves contacts to a file and lets you search by name.
5. Write a program that reads a file and creates a new file with all text **in uppercase**.

---

[⬅️ Previous: Exception Handling](12_Exception_Handling.md) | [Next: STL ➡️](14_STL.md)
