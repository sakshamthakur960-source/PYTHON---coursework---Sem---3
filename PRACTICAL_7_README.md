# Practical 7 – Magic Methods and OOP Principles

## Overview

This practical introduces four object-oriented programming concepts through small Python examples: magic methods, inheritance, polymorphism, and encapsulation.

## Objectives

- Define a special method such as `__repr__()`.
- Create a child class that inherits from a parent class.
- Use the same method name across different classes.
- Keep an attribute internal to a class and expose it through a method.

## Exercises explained

### 1. Magic methods

The `Point` class stores coordinates `x` and `y`. Its `__repr__()` method returns a readable representation in the form `Point(x, y)`. When the notebook prints `p1`, Python uses this representation.

### 2. Inheritance

The `Animal` class accepts a name and provides a `speak()` method that prints it. `Dog` inherits from `Animal` and contains `pass`, so it adds no new behavior. A `Dog` object can still use the constructor and method inherited from `Animal`.

### 3. Polymorphism

The `Cat` and `Fox` classes both define a method named `sound()`, but each implementation prints a different sound. The same method call, `sound()`, produces behavior appropriate to the object's class.

### 4. Encapsulation

`ScoreBoard` stores its score in `self.__score`. The double underscore triggers Python's name-mangling mechanism, making direct access less straightforward. The `get_score()` method provides a controlled way to retrieve the value.

This is an introductory demonstration of encapsulation; Python does not use double underscores as an absolute security barrier.

## Requirements

- Python 3.
- Jupyter Notebook or JupyterLab, or another Python environment.
- No third-party libraries are required.

## How to run

1. Open `PRACTICAL_7(2).ipynb`.
2. Run each code cell in order.
3. Observe the custom representation, inherited method output, different sounds, and retrieved score.

## Expected result

The notebook prints `Point(2, 3)`, then `Rex`, the Cat and Fox sounds, and finally the score `0`.

## Key concepts to remember

Magic methods, `__repr__()`, inheritance, parent and child classes, method overriding/implementation, polymorphism, encapsulation, name mangling, and getter methods.
