# Decorators in Python

> A powerful way to modify or extend the behavior of functions or classes without changing their source code.

## Prerequisites
- [OOP & Constructors](../python/oop-constructors.md) — for understanding how objects (and functions as objects) behave.
- First-class functions: Knowing that functions can be passed as arguments and returned from other functions.

## What Is It?
A **decorator** is a function that takes another function as an argument, adds some functionality, and returns a new function. It uses the `@decorator_name` syntax as "syntactic sugar."

## Why Does It Exist?
Decorators allow for **Clean Code** and **DRY (Don't Repeat Yourself)** principles. They are perfect for cross-cutting concerns like logging, timing, access control, and caching that shouldn't clutter the core logic of a function.

## How It Works
When you use `@my_decorator`, Python essentially does: `my_function = my_decorator(my_function)`.

### Closures
Decorators rely on **closures**—the ability of an inner function to "remember" the scope in which it was created, even after the outer function has finished executing.

## Key Concepts
- **`functools.wraps`**: Always use this to preserve the metadata (name, docstring) of the original function.
- **Args and Kwargs**: Using `*args, **kwargs` ensures the decorator can handle any function signature.
- **Class Decorators**: Decorators can also be applied to entire classes or implemented as classes themselves (using the `__call__` method).

## When To Use It
- **Authentication/Authorization**: Checking if a user is logged in before running a view.
- **Logging/Instrumentation**: Timing how long a function takes to execute.
- **Validation**: Checking if inputs meet certain criteria before processing.

## Tradeoffs
- **Debugging**: It can be harder to trace errors if they occur inside the decorator.
- **Readability**: Over-using decorators can make code behavior seem "magical" and harder for new developers to follow.

## Interview Angles
- **What is a decorator?**: Be able to explain it as a higher-order function that takes a function and returns a wrapper.
- **`@functools.wraps`**: Why is it important? (To prevent losing the original function's `__name__` and `__doc__`).
- **Chaining**: What happens if you use two decorators? (They are applied from bottom to top: `@A @B func` is `A(B(func))`).

## Code Example
```python
import functools
import time

def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start_time = time.perf_counter()
        result = func(*args, **kwargs)
        end_time = time.perf_counter()
        print(f"Finished {func.__name__} in {end_time - start_time:.4f}s")
        return result
    return wrapper

@timer
def heavy_computation():
    time.sleep(1)
    return "Done"

heavy_computation()
```

## Further Reading
- [Real Python: Primer on Python Decorators](https://realpython.com/primer-on-python-decorators/)
- [Python Docs: functools.wraps](https://docs.python.org/3/library/functools.html#functools.wraps)
