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
class Fish:

    def type(self):
        print("fish")

class Shark(Fish):

    def type(self):
        print("shark")

obj_goldfish = Fish()

obj_hammerhead = Shark()

for i in (obj_goldfish, obj_hammerhead):

    i.type()

## OUTPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/440c6c6c-b1e9-4f8c-a2a8-863895a8b975" />


## RESULT
Thus, the Python program to demonstrate Method Overriding using inheritance was executed successfully.
