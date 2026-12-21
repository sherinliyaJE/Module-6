# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
```
# 1. Create Class Beans
class Beans:
    def type(self):
        print("Vegetable")

    def color(self):
        print("Green")

# 2. Create Class Mango
class Mango:
    def type(self):
        print("Fruit")

    def color(self):
        print("Yellow")

# 3. Define Generic Function func(obj)
def func(obj):
    obj.type()
    obj.color()

# 4. Create Objects & Pass to func()
obj_beans = Beans()
obj_mango = Mango()

func(obj_beans)
func(obj_mango)
```
## Output
<img width="930" height="677" alt="Screenshot 2026-12-21 065121" src="https://github.com/user-attachments/assets/29a37ad3-4070-48a6-8877-289331ab90dd" />
<img width="245" height="292" alt="Screenshot 2026-12-21 065127" src="https://github.com/user-attachments/assets/6ede31e7-6f07-4bea-a365-6cab9e4d7d89" />


## Result
The Python program executed successfully, demonstrating polymorphism by using a single generic function func(obj) to invoke type() and color() on objects of two different classes (Beans and Mango).
