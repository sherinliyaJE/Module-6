# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
```
# 1. Create Class A
class A:
    def __init__(self, a):
        self.a = a

    # 2. Overload the < Operator
    def __lt__(self, o):
        if self.a < o.a:
            return "ob1 is less than ob2"
        else:
            return "ob2 is less than ob1"

# 3. Create Objects
ob1 = A(2)
ob2 = A(3)

# 4. Use < Operator
print(ob1 < ob2)
```
## Output
<img width="931" height="587" alt="Screenshot 2026-12-21 064854" src="https://github.com/user-attachments/assets/5bb48a72-af62-43e5-b6e7-21c03327f95c" />
<img width="342" height="165" alt="Screenshot 2026-12-21 064859" src="https://github.com/user-attachments/assets/3e3e4f3e-5eba-4171-afe0-f9d020cb763f" />

## Result
The Python program executed successfully, demonstrating operator overloading by defining the __lt__() magic method to customize the behavior of the less-than (<) operator for instances of class A.
