# OOP & Constructors

> Advanced object lifecycle, memory optimization, and metaprogramming.

## Prerequisites
- Basic Python class syntax.

## What Is It?
**Object-Oriented Programming (OOP)** in Python is a flexible system where classes are themselves objects and the creation process can be fully intercepted and customized.

## How It Works: The Expert View

### 1. The Creation Lifecycle
When you call `MyClass()`, Python executes the following:
1.  **`MyClass.__new__(cls)`**: The true constructor. It allocates memory for the object and returns the instance.
2.  **`MyClass.__init__(self)`**: The initializer. It sets up the object's state.
*Expert Tip: Use `__new__` for Singletons or when inheriting from immutable types like `tuple` or `str`.*

### 2. Metaclasses (The "Magic")
A **metaclass** is the class of a class. Just as an object is an instance of a class, a class is an instance of a metaclass (by default, `type`).
- **Purpose**: Metaclasses allow you to modify class creation (e.g., automatically registering classes, enforcing API standards, or injecting methods).

### 3. Memory Optimization: `__slots__`
By default, Python stores instance attributes in a dictionary (`self.__dict__`). This is flexible but memory-heavy.
- **`__slots__`**: By defining `__slots__ = ('name', 'age')`, you tell Python to use a fixed-size array instead of a dict. This can reduce memory usage by **40-50%** for objects with many instances.

## Key Concepts

### MRO (Method Resolution Order)
Python uses the **C3 Linearization** algorithm to determine the order in which base classes are searched for a method. 
- Use `ClassName.mro()` to debug complex multiple inheritance.
- `super()` doesn't just call the parent; it calls the next class in the MRO.

### Property Decorators & Descriptors
Descriptors are the underlying mechanism for `@property`, `@classmethod`, and `@staticmethod`. They are objects that define `__get__`, `__set__`, or `__delete__`.

## When To Use It
- **`__slots__`**: When you have millions of small objects (e.g., nodes in a graph).
- **Metaclasses**: When building frameworks (like Django ORM or Pydantic) where you need to inspect class attributes at creation time.
- **`__new__`**: When implementing the Singleton pattern.

## Tradeoffs
- **Metaclasses**: "Metaclasses are deeper magic than 99% of users should ever worry about." They make code very hard to read and debug.
- **`__slots__`**: Prevents the creation of a `__dict__`, meaning you can't add new attributes to the instance at runtime that weren't defined in `__slots__`.

## Interview Angles
- **`__init__` vs `__new__`**: `__new__` is a static method that returns an instance; `__init__` is an instance method that returns `None`.
- **Composition vs Inheritance**: Be ready to defend why "Composition over Inheritance" is usually better (reduces coupling, avoids fragile hierarchies).
- **Abstract Base Classes (ABCs)**: How to enforce that a subclass must implement certain methods (using `abc.ABC` and `@abstractmethod`).

## Code Example: Singleton via `__new__`
```python
class DatabaseConnection:
    _instance = None

    def __new__(cls, *args, **kwargs):
        if not cls._instance:
            print("Creating new instance")
            cls._instance = super().__new__(cls)
        return cls._instance

    def __init__(self, connection_string):
        self.connection_string = connection_string

# Both variables point to the same object
db1 = DatabaseConnection("url1")
db2 = DatabaseConnection("url2")

print(db1 is db2) # True
print(db2.connection_string) # "url2" (init still runs on the singleton!)
```

## Further Reading
- [Expert Python Programming (Metaclasses)](https://www.packtpub.com/product/expert-python-programming-fourth-edition/9781801071109)
- [Python's `__slots__` Documentation](https://docs.python.org/3/reference/datamodel.html#slots)
