# Generators and Iterators

> Advanced memory management and coroutine-style data flow.

## Prerequisites
- [OOP & Constructors](python/oop-constructors.md) — specifically the Iterator Protocol.

## What Is It?
A **Generator** is a function that returns an iterator object. It allows you to define an iterative algorithm by writing a single function that can pause its execution and resume later.

## How It Works: The Expert View

### 1. The Iterator Protocol
To be an "Iterator," an object must implement:
- `__iter__()`: Returns the iterator object itself.
- `__next__()`: Returns the next value or raises `StopIteration`.

### 2. Generator Internals
When a function contains `yield`, Python marks it as a generator. When called, it doesn't execute the code but returns a **generator frame**.
- **State Suspension**: The local variables, stack pointer, and exception state are all saved.
- **Resume**: When `next()` is called, the frame is loaded back into the evaluator, and execution continues.

### 3. Generators as Coroutines (Expert Depth)
Generators aren't just for output (`yield`); they can also take input using the `.send()` method.
- **`.send(value)`**: Resumes the generator and makes the `yield` expression evaluate to the sent value.
- **`.throw(type)`**: Raises an exception inside the generator.
- **`.close()`**: Raises `GeneratorExit` inside the generator to trigger cleanup.

## Key Concepts

### `yield from` (Delegation)
Allows a generator to delegate part of its operations to another generator.
```python
def sub_gen():
    yield 1
    yield 2

def main_gen():
    yield from sub_gen() # Cleaner than 'for x in sub_gen(): yield x'
    yield 3
```

### Resource Management
Generators are excellent for handling resources that need closing (like DB cursors) because the `finally` block in a generator will run when the generator is garbage collected or `.close()` is called.

## When To Use It
- **Data Pipelines**: Transforming massive amounts of data in stages.
- **Finite State Machines**: Using `.send()` to transition between states.
- **Infinite Streams**: Generating Fibonacci numbers, log monitors, or unique IDs.

## Tradeoffs
- **State Complexity**: If a generator has too many `yield` points and `send()` calls, it becomes hard to reason about (essentially a spaghetti-state machine).
- **No Backward Iteration**: Once a value is yielded, it's gone. You can't go back unless you cache the values.

## Interview Angles
- **`yield` vs `yield from`**: Explain that `yield from` is more than just a loop; it handles the bidirectional passage of `send()` and `throw()` to the sub-generator.
- **Memory Profiling**: Be ready to explain exactly how much memory a list of 1 million integers takes (~40MB) vs. a generator (fixed small size).
- **The "Prime" Example**: How would you implement a prime number generator efficiently? (Sieve of Eratosthenes via a generator).

## Code Example: Bidirectional Generator (Coroutine)
```python
def averager():
    """A generator that calculates a running average of sent values."""
    total = 0.0
    count = 0
    average = None
    while True:
        # Execution pauses here and waits for a .send()
        term = yield average 
        if term is None:
            break
        total += term
        count += 1
        average = total / count

avg = averager()
next(avg) # "Prime" the generator (reach the first yield)

print(avg.send(10)) # 10.0
print(avg.send(20)) # 15.0
print(avg.send(30)) # 20.0
avg.close()
```

## Further Reading
- [PEP 342: Coroutines via Enhanced Generators](https://peps.python.org/pep-0342/)
- [Fluent Python by Luciano Ramalho (Ch 14-16)](https://www.oreilly.com/library/view/fluent-python-2nd/9781492056348/)
