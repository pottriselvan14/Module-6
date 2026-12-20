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
        print("Fish is a water animal")

class Shark(Fish):
    def type(self):
        print("Shark is a dangerous fish")

f = Fish()
f.type()

s = Shark()
s.type()
## OUTPUT
<img width="750" height="262" alt="image" src="https://github.com/user-attachments/assets/72128e87-1cca-4a9d-9693-7d4ee1d678d8" />

## RESULT
the program was successfully
