# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```
# 1. Define the Class
class Rectangle:
    # 2. Initialize Variables
    def __init__(self, length=10, breadth=5):
        self.__length = length      # Private attribute
        self.__breadth = breadth    # Private attribute

        # 3. Print Values (accessed from within the class)
        print(f"Length: {self.__length}")
        print(f"Breadth: {self.__breadth}")

# 4. Instantiate the Object
rect = Rectangle()
```
## Output
<img width="932" height="487" alt="Screenshot 2026-12-21 064501" src="https://github.com/user-attachments/assets/0d7d0f57-55d3-481c-af5e-b3a36b78b36e" />
<img width="425" height="202" alt="Screenshot 2026-12-21 064505" src="https://github.com/user-attachments/assets/85260754-ced7-4c98-90d1-0c7015d13f7c" />

## Result
The program executed successfully, demonstrating encapsulation in Python by initializing the private attributes __length and __breadth inside the constructor and displaying their values from within the class.
