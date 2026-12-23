# AIM
To create an abstract class named `Shape` with an abstract method `calculate_area()` and implement this method in two subclasses, `Rectangle` and `Circle`.

# ALGORITHM
1. Import `ABC` and `abstractmethod` from the `abc` module.
2. Create an abstract class named `Shape`.
3. Define an abstract method `calculate_area()` inside the Shape class.
4. Create a subclass named `Rectangle` and initialize length and breadth.
5. Override the `calculate_area()` method to calculate the rectangle's area.
6. Create a subclass named `Circle` and initialize its radius.
7. Override the `calculate_area()` method to calculate the circle's area.
8. Create objects for Rectangle and Circle.
9. Call the `calculate_area()` method and display the results.

# PROGRAM

```python
from abc import ABC, abstractmethod
import math

class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):
    def __init__(self, length=10, breadth=5):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth

class Circle(Shape):
    def __init__(self, radius=7):
        self.radius = radius

    def calculate_area(self):
        return math.pi * self.radius * self.radius

r = Rectangle()
c = Circle()

print("Area of Rectangle:", r.calculate_area())
print("Area of Circle:", round(c.calculate_area(), 2))
```

# OUTPUT

```text
Area of Rectangle: 50
Area of Circle: 153.94
```

# RESULT

Thus, the Python program to create an abstract class Shape and implement the abstract method calculate_area() in Rectangle and Circle subclasses was executed successfully.
