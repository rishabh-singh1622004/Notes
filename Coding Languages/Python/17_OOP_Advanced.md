# 17 - OOP Advanced (Inheritance, Polymorphism, Encapsulation, Abstraction)

## The Four Pillars of OOP

```mermaid
graph TD
    A["Object-Oriented Programming"] --> B["Inheritance\n(Reuse code)"]
    A --> C["Polymorphism\n(Many forms)"]
    A --> D["Encapsulation\n(Hide data)"]
    A --> E["Abstraction\n(Hide complexity)"]
```

---

## 1. Inheritance

**Inheritance** allows a class (child) to inherit attributes and methods from another class (parent). It promotes **code reuse**.

```mermaid
flowchart TD
    A["Animal (Parent)"] --> B["Dog (Child)"]
    A --> C["Cat (Child)"]
    A --> D["Bird (Child)"]
```

### Basic Inheritance

```python
# Parent class (Base class)
class Animal:
    def __init__(self, name, sound):
        self.name = name
        self.sound = sound
    
    def speak(self):
        print(f"{self.name} says {self.sound}!")
    
    def info(self):
        print(f"I am {self.name}")

# Child class (Derived class)
class Dog(Animal):
    def fetch(self):
        print(f"{self.name} fetches the ball!")

class Cat(Animal):
    def purr(self):
        print(f"{self.name} is purring...")

# Usage
dog = Dog("Buddy", "Woof")
dog.speak()   # Buddy says Woof!  (inherited from Animal)
dog.fetch()   # Buddy fetches the ball!  (Dog's own method)
dog.info()    # I am Buddy  (inherited)

cat = Cat("Whiskers", "Meow")
cat.speak()   # Whiskers says Meow!
cat.purr()    # Whiskers is purring...
```

### `super()` — Call the Parent

Use `super()` to call the parent class's methods, especially `__init__`.

```python
class Animal:
    def __init__(self, name, species):
        self.name = name
        self.species = species

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name, "Canine")  # call parent's __init__
        self.breed = breed  # add Dog-specific attribute
    
    def __str__(self):
        return f"{self.name} ({self.breed}) - {self.species}"

dog = Dog("Buddy", "Golden Retriever")
print(dog)  # Buddy (Golden Retriever) - Canine
```

### Method Overriding

Child class can **replace** a parent's method with its own version.

```python
class Shape:
    def area(self):
        return 0
    
    def describe(self):
        print(f"I am a shape with area {self.area()}")

class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    def area(self):  # overrides parent's area()
        return self.width * self.height

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius
    
    def area(self):  # overrides parent's area()
        return 3.14159 * self.radius ** 2

rect = Rectangle(5, 3)
circ = Circle(4)

rect.describe()  # I am a shape with area 15
circ.describe()  # I am a shape with area 50.26...
```

### Multiple Inheritance

A class can inherit from **multiple** parent classes.

```python
class Flyable:
    def fly(self):
        print(f"{self.name} is flying!")

class Swimmable:
    def swim(self):
        print(f"{self.name} is swimming!")

class Duck(Flyable, Swimmable):
    def __init__(self, name):
        self.name = name

duck = Duck("Donald")
duck.fly()   # Donald is flying!
duck.swim()  # Donald is swimming!
```

```mermaid
flowchart TD
    A["Flyable"] --> C["Duck"]
    B["Swimmable"] --> C
```

### `isinstance()` and `issubclass()`

```python
class Animal:
    pass

class Dog(Animal):
    pass

dog = Dog()

print(isinstance(dog, Dog))      # True
print(isinstance(dog, Animal))   # True (Dog IS an Animal)

print(issubclass(Dog, Animal))   # True
print(issubclass(Animal, Dog))   # False
```

---

## 2. Polymorphism

**Polymorphism** means "many forms" — the same method name behaves differently for different classes.

### Method Polymorphism

```python
class Dog:
    def speak(self):
        return "Woof!"

class Cat:
    def speak(self):
        return "Meow!"

class Duck:
    def speak(self):
        return "Quack!"

# Same method name, different behavior
animals = [Dog(), Cat(), Duck()]

for animal in animals:
    print(animal.speak())
# Woof!
# Meow!
# Quack!
```

### Polymorphism with Functions

```python
def make_animal_speak(animal):
    print(animal.speak())  # works with any object that has speak()

make_animal_speak(Dog())   # Woof!
make_animal_speak(Cat())   # Meow!
make_animal_speak(Duck())  # Quack!
```

### Built-in Polymorphism

```python
# len() works on different types
print(len("Hello"))       # 5 (string)
print(len([1, 2, 3]))     # 3 (list)
print(len({"a": 1}))      # 1 (dict)

# + works differently for different types
print(3 + 5)              # 8 (addition)
print("Hello" + " World") # Hello World (concatenation)
print([1, 2] + [3, 4])    # [1, 2, 3, 4] (list merge)
```

### Operator Overloading

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
    
    def __str__(self):
        return f"Vector({self.x}, {self.y})"
    
    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

v1 = Vector(2, 3)
v2 = Vector(4, 1)
v3 = v1 + v2        # uses __add__
print(v3)            # Vector(6, 4)
print(v1 == v2)      # False — uses __eq__
```

---

## 3. Encapsulation

**Encapsulation** means **hiding** internal data and only exposing what's necessary. This protects data from accidental modification.

### Access Levels in Python

| Convention      | Syntax       | Meaning                       |
|-----------------|--------------|-------------------------------|
| Public          | `self.name`  | Accessible from anywhere      |
| Protected       | `self._name` | "Don't touch" (convention)    |
| Private         | `self.__name`| Name-mangled (hard to access) |

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner         # public
        self._account_type = "Savings"  # protected (convention)
        self.__balance = balance   # private (name-mangled)
    
    # Getter — controlled way to READ private data
    def get_balance(self):
        return self.__balance
    
    # Setter — controlled way to MODIFY private data
    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
        else:
            print("Amount must be positive!")
    
    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
        else:
            print("Invalid withdrawal!")

acc = BankAccount("Alice", 1000)

# Public — accessible
print(acc.owner)             # Alice

# Protected — accessible but shouldn't be
print(acc._account_type)     # Savings

# Private — not directly accessible
# print(acc.__balance)       # ❌ AttributeError!
print(acc.get_balance())     # ✅ 1000

# Can still access via name mangling (but DON'T!)
print(acc._BankAccount__balance)  # 1000 (not recommended)
```

### Using `@property` Decorator

A more Pythonic way to create getters and setters.

```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius
    
    @property
    def celsius(self):
        return self._celsius
    
    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Temperature below absolute zero!")
        self._celsius = value
    
    @property
    def fahrenheit(self):
        return (self._celsius * 9/5) + 32

# Usage — looks like an attribute, but runs a method!
temp = Temperature(25)
print(temp.celsius)      # 25   (calls getter)
print(temp.fahrenheit)   # 77.0 (computed property)

temp.celsius = 30        # calls setter
print(temp.celsius)      # 30

# temp.celsius = -300    # ❌ ValueError: Temperature below absolute zero!
```

---

## 4. Abstraction

**Abstraction** means hiding complex implementation and showing only the essential features. Use **abstract classes** to define a common interface.

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass  # no implementation — child MUST override
    
    @abstractmethod
    def perimeter(self):
        pass

# ❌ Cannot create instance of abstract class
# shape = Shape()  # TypeError!

# ✅ Must implement ALL abstract methods
class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    def area(self):
        return self.width * self.height
    
    def perimeter(self):
        return 2 * (self.width + self.height)

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius
    
    def area(self):
        return 3.14159 * self.radius ** 2
    
    def perimeter(self):
        return 2 * 3.14159 * self.radius

rect = Rectangle(5, 3)
circ = Circle(4)

print(f"Rectangle: Area={rect.area()}, Perimeter={rect.perimeter()}")
print(f"Circle: Area={circ.area():.2f}, Perimeter={circ.perimeter():.2f}")
```

```mermaid
flowchart TD
    A["Shape (Abstract)\n- area() = ?\n- perimeter() = ?"] --> B["Rectangle\n- area() = w × h\n- perimeter() = 2(w+h)"]
    A --> C["Circle\n- area() = πr²\n- perimeter() = 2πr"]
    style A fill:#ff9800,color:#fff
```

---

## Class Methods and Static Methods

### `@classmethod` — Works on the Class Itself

```python
class Student:
    student_count = 0
    
    def __init__(self, name):
        self.name = name
        Student.student_count += 1
    
    @classmethod
    def get_count(cls):
        return cls.student_count
    
    @classmethod
    def from_string(cls, data_string):
        name, age = data_string.split("-")
        return cls(name)

s1 = Student("Alice")
s2 = Student("Bob")
print(Student.get_count())  # 2

s3 = Student.from_string("Charlie-25")
print(s3.name)  # Charlie
```

### `@staticmethod` — Doesn't Access Class or Instance

```python
class MathUtils:
    @staticmethod
    def add(a, b):
        return a + b
    
    @staticmethod
    def is_even(n):
        return n % 2 == 0

print(MathUtils.add(3, 5))      # 8
print(MathUtils.is_even(4))     # True
```

### Comparison

| Type             | Accesses Instance? | Accesses Class? | Decorator        |
|------------------|--------------------|-----------------| -----------------|
| Instance method  | Yes (`self`)       | Yes             | None             |
| Class method     | No                 | Yes (`cls`)     | `@classmethod`   |
| Static method    | No                 | No              | `@staticmethod`  |

---

## Practical Example: Employee System

```python
from abc import ABC, abstractmethod

class Employee(ABC):
    def __init__(self, name, emp_id):
        self.name = name
        self.emp_id = emp_id
    
    @abstractmethod
    def calculate_salary(self):
        pass
    
    def __str__(self):
        return f"{self.name} (ID: {self.emp_id}) - Salary: ${self.calculate_salary():,.2f}"

class FullTimeEmployee(Employee):
    def __init__(self, name, emp_id, monthly_salary):
        super().__init__(name, emp_id)
        self._monthly_salary = monthly_salary
    
    def calculate_salary(self):
        return self._monthly_salary * 12

class PartTimeEmployee(Employee):
    def __init__(self, name, emp_id, hourly_rate, hours_per_week):
        super().__init__(name, emp_id)
        self._hourly_rate = hourly_rate
        self._hours_per_week = hours_per_week
    
    def calculate_salary(self):
        return self._hourly_rate * self._hours_per_week * 52

# Usage
employees = [
    FullTimeEmployee("Alice", "E001", 5000),
    PartTimeEmployee("Bob", "E002", 25, 20),
    FullTimeEmployee("Charlie", "E003", 7000),
]

for emp in employees:
    print(emp)
```

---

## Summary

| Pillar          | Key Idea                          | Python Tool                     |
|-----------------|-----------------------------------|---------------------------------|
| Inheritance     | Reuse code from parent class      | `class Child(Parent):`          |
| Polymorphism    | Same method, different behavior   | Method overriding               |
| Encapsulation   | Hide and protect data             | `__private`, `@property`        |
| Abstraction     | Hide complexity, show interface   | `ABC`, `@abstractmethod`        |
| `super()`       | Call parent's method              | `super().__init__()`            |
| Class method    | Work with the class itself        | `@classmethod`                  |
| Static method   | Utility function in a class       | `@staticmethod`                 |

---

**Previous:** [← 16 - OOP Basics](16_OOP_Basics.md)
**Next:** [18 - Iterators and Generators →](18_Iterators_and_Generators.md)
