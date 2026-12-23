# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python
# AIM
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type()`, and a child class `Shark` that overrides the `type()` method.

# ALGORITHM
1. Define a parent class named `Fish`.
2. Define a method `type()` inside the Fish class to print "fish".
3. Create a child class named `Shark` that inherits from the Fish class.
4. Override the `type()` method inside the Shark class to print "shark".
5. Create an object of the Fish class named `obj_goldfish`.
6. Create an object of the Shark class named `obj_hammerhead`.
7. Use a for loop to iterate through both objects.
8. Call the `type()` method for each object.
9. Display the output.

# PROGRAM

```python
class Fish:
    def type(self):
        print("fish")

class Shark(Fish):
    def type(self):
        print("shark")

obj_goldfish = Fish()
obj_hammerhead = Shark()

for obj in (obj_goldfish, obj_hammerhead):
    obj.type()
```

# OUTPUT

```text
fish
shark
```

# RESULT

Thus, the Python program to demonstrate method overriding using Fish and Shark classes was executed successfully.
