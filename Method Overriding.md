# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:

1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:
```
class Fish:
    def type(self):
        print("fish")

class Shark(Fish):
    def type(self):
        print("shark")

obj_goldfish = Fish()
obj_hammerhead = Shark()

for fish in (obj_goldfish, obj_hammerhead):
    fish.type()
```    
## OUTPUT
<img width="913" height="487" alt="Screenshot 2026-12-21 064656" src="https://github.com/user-attachments/assets/536654a3-c3b8-445c-b45b-bde03bad4daf" />
<img width="257" height="485" alt="Screenshot 2026-12-21 064700" src="https://github.com/user-attachments/assets/914992d9-cc42-4740-8361-b4f17fcf9cd4" />

## RESULT
The Python program executed successfully, demonstrating inheritance and method overriding in Python by calling type() on both Fish (obj_goldfish) and Shark (obj_hammerhead) instances within a loop.
