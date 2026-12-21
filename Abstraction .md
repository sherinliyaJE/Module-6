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
```
from abc import ABC, abstractmethod
import math

# 1 & 2. Create Abstract Class Shape
class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

# 3. Create Subclass Rectangle
class Rectangle(Shape):
    def __init__(self, length=5, breadth=10):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth

# 4. Create Subclass Circle
class Circle(Shape):
    def __init__(self, radius=7):
        self.radius = radius

    def calculate_area(self):
        return math.pi * (self.radius ** 2)

# 5. Create Objects & Call Methods
rect = Rectangle()          # Uses default length=5, breadth=10
circle = Circle()           # Uses default radius=7

print(f"Area of Rectangle: {rect.calculate_area()}")
print(f"Area of Circle: {circle.calculate_area():.2f}")
```
## Output
<img width="928" height="680" alt="Screenshot 2026-12-21 064309" src="https://github.com/user-attachments/assets/f8abf966-1aba-4503-aa37-8c6d7833d01e" />
<img width="430" height="252" alt="Screenshot 2026-12-21 064314" src="https://github.com/user-attachments/assets/89dafdcc-35a0-4529-8b4a-c6cc8aabfc90" />

## Result
The program was executed successfully, demonstrating abstraction and method overriding in Python by computing the area of both the Rectangle and Circle subclasses.
