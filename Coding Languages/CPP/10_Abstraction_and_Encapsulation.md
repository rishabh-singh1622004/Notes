# Chapter 10 — Abstraction & Encapsulation

## What is Encapsulation?

Encapsulation means **wrapping data and methods together** into a single unit (class) and **restricting direct access** to the data. You control access through **public methods** (getters/setters).

### Real-World Analogy

Think of a **TV Remote**:
- You press buttons (public interface)
- You don't see the circuit board inside (private implementation)
- The internal details are **hidden** from you

```mermaid
flowchart LR
    subgraph "Encapsulated Class"
        direction TB
        A["Private Data\n(hidden inside)"]
        B["Public Methods\n(controlled access)"]
    end
    C["Outside World"] -->|"uses"| B
    B -->|"accesses"| A
    C -.->|"❌ blocked"| A
```

---

## 1. Encapsulation in Practice

```cpp
#include <iostream>
using namespace std;

class Employee {
private:
    // Hidden data — can't be accessed directly
    string name;
    double salary;
    int age;

public:
    // Constructor
    Employee(string n, double s, int a) {
        setName(n);
        setSalary(s);
        setAge(a);
    }

    // Setter with validation
    void setName(string n) {
        if (!n.empty()) {
            name = n;
        }
    }

    void setSalary(double s) {
        if (s > 0) {
            salary = s;
        } else {
            cout << "Salary must be positive!" << endl;
        }
    }

    void setAge(int a) {
        if (a >= 18 && a <= 65) {
            age = a;
        } else {
            cout << "Age must be between 18 and 65!" << endl;
        }
    }

    // Getters
    string getName() { return name; }
    double getSalary() { return salary; }
    int getAge() { return age; }

    void display() {
        cout << "Name: " << name
             << ", Age: " << age
             << ", Salary: $" << salary << endl;
    }
};

int main() {
    Employee e("Alice", 50000, 30);
    e.display();

    // e.salary = -100;    // ❌ Can't access private member
    e.setSalary(-100);      // ✅ Validation catches invalid input!

    e.setSalary(60000);
    e.display();

    return 0;
}
```

**Output:**
```
Name: Alice, Age: 30, Salary: $50000
Salary must be positive!
Name: Alice, Age: 30, Salary: $60000
```

### Benefits of Encapsulation

| Benefit | Explanation |
|---------|-------------|
| **Data Protection** | Invalid data is rejected by setters |
| **Flexibility** | Change internal logic without affecting users |
| **Maintainability** | Bugs are easier to find — data changes only through methods |
| **Control** | You decide what's accessible and what's hidden |

---

## What is Abstraction?

Abstraction means **showing only the essential features** and **hiding the implementation details**. The user knows **what** something does, not **how** it does it.

### Real-World Analogy

When you **drive a car**:
- You know: steering wheel turns the car, pedal makes it go
- You don't know: how the engine combustion works internally

```mermaid
flowchart TD
    subgraph "What You See (Abstraction)"
        A["start()"]
        B["accelerate()"]
        C["brake()"]
    end
    subgraph "What's Hidden (Implementation)"
        D["Fuel injection system"]
        E["Gear mechanism"]
        F["Brake pad friction"]
    end
    A -.->|"internally uses"| D
    B -.->|"internally uses"| E
    C -.->|"internally uses"| F
```

---

## 2. Abstraction Using Abstract Classes

An **abstract class** defines a common interface. Derived classes provide the actual implementation.

```cpp
#include <iostream>
using namespace std;

// Abstract class — defines WHAT to do
class DatabaseConnector {
public:
    // Pure virtual functions — derived classes MUST implement
    virtual void connect() = 0;
    virtual void disconnect() = 0;
    virtual void query(string sql) = 0;

    virtual ~DatabaseConnector() {}
};

// Concrete class — defines HOW to do it
class MySQLConnector : public DatabaseConnector {
public:
    void connect() override {
        cout << "Connecting to MySQL database..." << endl;
    }

    void disconnect() override {
        cout << "Disconnecting from MySQL." << endl;
    }

    void query(string sql) override {
        cout << "MySQL executing: " << sql << endl;
    }
};

class PostgreSQLConnector : public DatabaseConnector {
public:
    void connect() override {
        cout << "Connecting to PostgreSQL database..." << endl;
    }

    void disconnect() override {
        cout << "Disconnecting from PostgreSQL." << endl;
    }

    void query(string sql) override {
        cout << "PostgreSQL executing: " << sql << endl;
    }
};

int main() {
    // User doesn't need to know internal details
    DatabaseConnector *db;

    // Use MySQL
    db = new MySQLConnector();
    db->connect();
    db->query("SELECT * FROM users");
    db->disconnect();
    delete db;

    cout << "---" << endl;

    // Switch to PostgreSQL — same interface!
    db = new PostgreSQLConnector();
    db->connect();
    db->query("SELECT * FROM users");
    db->disconnect();
    delete db;

    return 0;
}
```

**Output:**
```
Connecting to MySQL database...
MySQL executing: SELECT * FROM users
Disconnecting from MySQL.
---
Connecting to PostgreSQL database...
PostgreSQL executing: SELECT * FROM users
Disconnecting from PostgreSQL.
```

---

## 3. Abstraction Using Header Files

Another form of abstraction: you use functions from libraries (`cout`, `sort`, `vector`) without knowing their implementation.

```cpp
#include <algorithm>   // You use sort() without knowing how it's coded
#include <vector>
#include <iostream>
using namespace std;

int main() {
    vector<int> nums = {5, 2, 8, 1, 9};

    sort(nums.begin(), nums.end());  // Abstraction! You don't care HOW it sorts

    for (int n : nums) cout << n << " ";
    // Output: 1 2 5 8 9
    return 0;
}
```

---

## 4. Encapsulation vs Abstraction

| Feature | Encapsulation | Abstraction |
|---------|---------------|-------------|
| **Focus** | **Hiding data** | **Hiding complexity** |
| **What it hides** | Internal data (variables) | Implementation details |
| **How** | Access modifiers (private, public) | Abstract classes, interfaces |
| **Goal** | Protect data from misuse | Simplify usage |
| **Analogy** | Capsule wrapping medicine | Car dashboard (hide engine) |

```mermaid
flowchart LR
    subgraph "Encapsulation"
        A["Private: balance = 1000"]
        B["Public: getBalance()"]
        A ---|"protected by"| B
    end
    subgraph "Abstraction"
        C["User calls: pay()"]
        D["Internal: validate, deduct, log, notify"]
        C ---|"hides"| D
    end
```

---

## 5. Interfaces in C++ (Pure Abstract Classes)

C++ doesn't have a separate `interface` keyword (like Java). Instead, you create a class with **only pure virtual functions**.

```cpp
#include <iostream>
using namespace std;

// Interface — all pure virtual
class Printable {
public:
    virtual void print() = 0;
    virtual ~Printable() {}
};

class Serializable {
public:
    virtual string serialize() = 0;
    virtual ~Serializable() {}
};

// A class can implement multiple interfaces
class Document : public Printable, public Serializable {
    string content;
public:
    Document(string c) : content(c) {}

    void print() override {
        cout << "Document: " << content << endl;
    }

    string serialize() override {
        return "{\"content\": \"" + content + "\"}";
    }
};

int main() {
    Document doc("Hello World");
    doc.print();
    cout << doc.serialize() << endl;

    return 0;
}
```

**Output:**
```
Document: Hello World
{"content": "Hello World"}
```

---

## 6. Complete Example: ATM System

Combining encapsulation and abstraction in a realistic example.

```cpp
#include <iostream>
#include <string>
using namespace std;

class ATM {
private:
    // Encapsulated data
    string accountHolder;
    double balance;
    int pin;

    // Private helper — hidden from user
    bool verifyPin(int inputPin) {
        return inputPin == pin;
    }

public:
    ATM(string name, double bal, int p)
        : accountHolder(name), balance(bal), pin(p) {}

    // Abstracted interface — user only sees these
    void checkBalance(int inputPin) {
        if (!verifyPin(inputPin)) {
            cout << "Invalid PIN!" << endl;
            return;
        }
        cout << "Balance: $" << balance << endl;
    }

    void deposit(int inputPin, double amount) {
        if (!verifyPin(inputPin)) {
            cout << "Invalid PIN!" << endl;
            return;
        }
        if (amount <= 0) {
            cout << "Invalid amount!" << endl;
            return;
        }
        balance += amount;
        cout << "Deposited $" << amount << ". New balance: $" << balance << endl;
    }

    void withdraw(int inputPin, double amount) {
        if (!verifyPin(inputPin)) {
            cout << "Invalid PIN!" << endl;
            return;
        }
        if (amount <= 0 || amount > balance) {
            cout << "Invalid amount or insufficient funds!" << endl;
            return;
        }
        balance -= amount;
        cout << "Withdrew $" << amount << ". New balance: $" << balance << endl;
    }
};

int main() {
    ATM myAccount("Alice", 5000, 1234);

    myAccount.checkBalance(1234);       // Balance: $5000
    myAccount.deposit(1234, 500);       // Deposited $500
    myAccount.withdraw(1234, 200);      // Withdrew $200
    myAccount.withdraw(9999, 100);      // Invalid PIN!

    return 0;
}
```

---

## Practice Exercises

1. Create a `MusicPlayer` class that encapsulates a playlist and provides public methods `play()`, `pause()`, `next()`, `previous()`.
2. Create an abstract `PaymentMethod` class with derived classes `CreditCard`, `DebitCard`, and `UPI`. Each implements `pay(double amount)`.
3. Build a `StudentRecord` system with encapsulated grades and methods to calculate GPA.
4. Create an interface `Drawable` with a `draw()` method. Implement it in `Circle`, `Square`, and `Triangle` classes.

---

[⬅️ Previous: Inheritance & Polymorphism](09_Inheritance_and_Polymorphism.md) | [Next: Templates ➡️](11_Templates.md)
