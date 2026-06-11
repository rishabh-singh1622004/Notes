# 16 - OOP Basics (Object-Oriented Programming)

## What is OOP?

**Object-Oriented Programming (OOP)** is a way of organizing code around **objects** that contain both data and behavior, instead of just writing functions.

```mermaid
flowchart LR
    subgraph "Real World"
        A["Car"]
        A1["Color: Red"]
        A2["Speed: 120"]
        A3["drive()"]
        A4["brake()"]
    end
    subgraph "Python"
        B["Object"]
        B1["Attributes (data)"]
        B2["Methods (functions)"]
    end
    A --> B
    A1 & A2 --> B1
    A3 & A4 --> B2
```

### Key Concepts

| Concept    | Real World          | Python                         |
|------------|---------------------|--------------------------------|
| **Class**  | Blueprint of a house| Template to create objects     |
| **Object** | Actual house        | Instance created from a class  |
| **Attribute**| House color       | Variable inside a class        |
| **Method** | Open the door       | Function inside a class        |

---

## Creating a Class

```python
class Dog:
    # Class attribute (shared by all dogs)
    species = "Canine"
    
    # Constructor (runs when creating an object)
    def __init__(self, name, age):
        # Instance attributes (unique to each dog)
        self.name = name
        self.age = age
    
    # Method (behavior)
    def bark(self):
        print(f"{self.name} says Woof!")
    
    def info(self):
        print(f"{self.name} is {self.age} years old")
```

### What is `self`?

`self` refers to the **current object** (the instance calling the method). It must be the first parameter of every method.

```mermaid
flowchart TD
    A["class Dog"] -->|"Dog('Buddy', 3)"| B["Object: buddy"]
    A -->|"Dog('Max', 5)"| C["Object: max"]
    B --> B1["self.name = 'Buddy'"]
    B --> B2["self.age = 3"]
    C --> C1["self.name = 'Max'"]
    C --> C2["self.age = 5"]
```

---

## Creating Objects (Instances)

```python
class Dog:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def bark(self):
        print(f"{self.name} says Woof!")

# Create objects
buddy = Dog("Buddy", 3)
max_dog = Dog("Max", 5)

# Access attributes
print(buddy.name)    # Buddy
print(max_dog.age)   # 5

# Call methods
buddy.bark()         # Buddy says Woof!
max_dog.bark()       # Max says Woof!
```

---

## The `__init__()` Constructor

The `__init__` method is called **automatically** when you create a new object. Use it to set up initial values.

```python
class Student:
    def __init__(self, name, grade):
        self.name = name
        self.grade = grade
        self.courses = []  # default empty list
    
    def enroll(self, course):
        self.courses.append(course)
        print(f"{self.name} enrolled in {course}")
    
    def show_courses(self):
        print(f"{self.name}'s courses: {', '.join(self.courses)}")

# Usage
s1 = Student("Alice", "A")
s1.enroll("Math")
s1.enroll("Science")
s1.show_courses()  # Alice's courses: Math, Science
```

---

## Instance vs Class Attributes

```python
class Car:
    # Class attribute — shared by ALL cars
    wheels = 4
    
    def __init__(self, brand, color):
        # Instance attributes — unique to each car
        self.brand = brand
        self.color = color

car1 = Car("Toyota", "Red")
car2 = Car("Honda", "Blue")

# Instance attributes (different for each)
print(car1.brand)    # Toyota
print(car2.brand)    # Honda

# Class attribute (same for all)
print(car1.wheels)   # 4
print(car2.wheels)   # 4
print(Car.wheels)    # 4

# Changing class attribute affects all instances
Car.wheels = 6
print(car1.wheels)   # 6
print(car2.wheels)   # 6
```

---

## Instance Methods

Regular methods that work on individual objects.

```python
class Circle:
    def __init__(self, radius):
        self.radius = radius
    
    def area(self):
        return 3.14159 * self.radius ** 2
    
    def circumference(self):
        return 2 * 3.14159 * self.radius

c = Circle(5)
print(f"Area: {c.area():.2f}")             # Area: 78.54
print(f"Circumference: {c.circumference():.2f}")  # Circumference: 31.42
```

---

## Modifying and Deleting Attributes

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

p = Person("Alice", 25)

# Modify attribute
p.age = 26
print(p.age)  # 26

# Add new attribute (dynamic!)
p.email = "alice@example.com"
print(p.email)  # alice@example.com

# Delete attribute
del p.email
# print(p.email)  # ❌ AttributeError

# Check if attribute exists
print(hasattr(p, "name"))   # True
print(hasattr(p, "email"))  # False
```

---

## Special (Magic/Dunder) Methods

Methods with double underscores that give classes special behavior.

### `__str__()` — String Representation

```python
class Book:
    def __init__(self, title, author):
        self.title = title
        self.author = author
    
    def __str__(self):
        return f"'{self.title}' by {self.author}"

book = Book("Python 101", "John")
print(book)  # 'Python 101' by John  (instead of <Book object at 0x...>)
```

### `__repr__()` — Developer Representation

```python
class Book:
    def __init__(self, title, author):
        self.title = title
        self.author = author
    
    def __str__(self):
        return f"'{self.title}' by {self.author}"
    
    def __repr__(self):
        return f"Book('{self.title}', '{self.author}')"

book = Book("Python 101", "John")
print(str(book))   # 'Python 101' by John
print(repr(book))  # Book('Python 101', 'John')
```

### `__len__()` — Custom Length

```python
class Playlist:
    def __init__(self, name, songs):
        self.name = name
        self.songs = songs
    
    def __len__(self):
        return len(self.songs)

p = Playlist("Favorites", ["Song A", "Song B", "Song C"])
print(len(p))  # 3
```

### `__eq__()` — Custom Equality

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

p1 = Point(1, 2)
p2 = Point(1, 2)
p3 = Point(3, 4)

print(p1 == p2)  # True
print(p1 == p3)  # False
```

### Common Magic Methods

| Method           | Purpose                    | Triggered By      |
|------------------|----------------------------|--------------------|
| `__init__`       | Constructor                | `obj = Class()`    |
| `__str__`        | Human-readable string      | `print(obj)`       |
| `__repr__`       | Developer string           | `repr(obj)`        |
| `__len__`        | Length                     | `len(obj)`         |
| `__eq__`         | Equality                   | `obj1 == obj2`     |
| `__lt__`         | Less than                  | `obj1 < obj2`      |
| `__add__`        | Addition                   | `obj1 + obj2`      |
| `__getitem__`    | Indexing                   | `obj[key]`         |
| `__contains__`   | Membership                 | `item in obj`      |
| `__del__`        | Destructor                 | `del obj`          |

---

## Practical Example: Bank Account

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance
    
    def deposit(self, amount):
        if amount > 0:
            self.balance += amount
            print(f"Deposited ${amount}. Balance: ${self.balance}")
        else:
            print("Deposit amount must be positive!")
    
    def withdraw(self, amount):
        if amount > self.balance:
            print(f"Insufficient funds! Balance: ${self.balance}")
        elif amount <= 0:
            print("Withdrawal amount must be positive!")
        else:
            self.balance -= amount
            print(f"Withdrew ${amount}. Balance: ${self.balance}")
    
    def __str__(self):
        return f"Account({self.owner}, Balance: ${self.balance})"

# Usage
acc = BankAccount("Alice", 1000)
print(acc)              # Account(Alice, Balance: $1000)
acc.deposit(500)        # Deposited $500. Balance: $1500
acc.withdraw(200)       # Withdrew $200. Balance: $1300
acc.withdraw(2000)      # Insufficient funds! Balance: $1300
```

---

## Practical Example: Todo List

```python
class TodoList:
    def __init__(self):
        self.tasks = []
    
    def add_task(self, task):
        self.tasks.append({"task": task, "done": False})
        print(f"Added: {task}")
    
    def complete_task(self, index):
        if 0 <= index < len(self.tasks):
            self.tasks[index]["done"] = True
            print(f"Completed: {self.tasks[index]['task']}")
        else:
            print("Invalid task number!")
    
    def show_tasks(self):
        if not self.tasks:
            print("No tasks!")
            return
        for i, task in enumerate(self.tasks):
            status = "✅" if task["done"] else "❌"
            print(f"  {i}. {status} {task['task']}")
    
    def __len__(self):
        return len(self.tasks)

# Usage
todo = TodoList()
todo.add_task("Learn Python")
todo.add_task("Build a project")
todo.add_task("Practice daily")
todo.complete_task(0)
todo.show_tasks()
print(f"Total tasks: {len(todo)}")
```

---

## Summary

| Concept           | Example                          | Description                     |
|-------------------|----------------------------------|---------------------------------|
| Class             | `class Dog:`                     | Blueprint/template              |
| Object            | `buddy = Dog("Buddy", 3)`       | Instance of a class             |
| `__init__`        | `def __init__(self, name):`      | Constructor                     |
| `self`            | `self.name = name`               | Reference to current object     |
| Instance attribute| `self.name`                      | Unique to each object           |
| Class attribute   | Defined outside `__init__`       | Shared by all objects           |
| Method            | `def bark(self):`                | Function inside a class         |
| `__str__`         | `def __str__(self):`             | Custom print output             |
| Magic methods     | `__len__`, `__eq__`, etc.        | Special behavior hooks          |

---

**Previous:** [← 15 - Exception Handling](15_Exception_Handling.md)
**Next:** [17 - OOP Advanced →](17_OOP_Advanced.md)
