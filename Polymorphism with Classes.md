# # 🐍 Python OOP: Polymorphism with Classes
# AIM
To create two classes, `Beans` and `Mango`, and define a generic function that accepts any object and determines its type (Fruit or Vegetable) and color using polymorphism.

# ALGORITHM
1. Create a class named `Beans`.
2. Define the `type()` method to print "Vegetable".
3. Define the `color()` method to print "Green".
4. Create a class named `Mango`.
5. Define the `type()` method to print "Fruit".
6. Define the `color()` method to print "Yellow".
7. Define a generic function named `func(obj)`.
8. Call the `type()` and `color()` methods inside the function.
9. Create objects for Beans and Mango classes.
10. Pass both objects to the generic function.
11. Display the output.

# PROGRAM

```python
class Beans:
    def type(self):
        print("Vegetable")

    def color(self):
        print("Green")

class Mango:
    def type(self):
        print("Fruit")

    def color(self):
        print("Yellow")

def func(obj):
    obj.type()
    obj.color()

obj1 = Beans()
obj2 = Mango()

func(obj1)
func(obj2)
```

# OUTPUT

```text
Vegetable
Green
Fruit
Yellow
```

# RESULT

Thus, the Python program to demonstrate polymorphism using Beans and Mango classes was executed successfully.
