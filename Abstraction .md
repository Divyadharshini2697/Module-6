# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
from abc import ABC, abstractmethod

class Shape(ABC):

    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):

    def calculate_area(self):
        length = 10
        breadth = 5
        print("Rectangle Area:", length * breadth)

class Circle(Shape):

    def calculate_area(self):
        radius = 7
        print("Circle Area:", 3.14 * radius * radius)

r = Rectangle()

c = Circle()

r.calculate_area()

c.calculate_area()

## Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fb4f1ae9-f50e-44cb-99f9-abb8fc356ad8" />


## Result
Thus, the Python program to demonstrate an abstract class and abstract method using Shape, Rectangle, and Circle was executed successfully.
