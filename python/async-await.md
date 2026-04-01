# Async/Await in Python

> Mastering concurrency and the internals of the Python event loop.

## Prerequisites
- [Generators](python/generators.md) — specifically the concept of pausing/resuming execution.
- [Event Loop Internals](python/async-await.md)

## What Is It?
**Asynchronous programming** in Python is a cooperative multitasking model that allows a single thread to handle thousands of concurrent I/O operations by yielding control when waiting for external resources.

## How It Works: The Expert View

### 1. The Event Loop Internals
The Event Loop is essentially a `while True` loop that monitors file descriptors for I/O events.
- **Syscalls**: On Linux, it uses `epoll`; on macOS, `kqueue`; on Windows, `IOCP`.
- **The Mechanism**: When you `await socket.read()`, the coroutine is suspended. The event loop registers the socket's file descriptor with the OS. When data arrives, the OS notifies the loop, which then resumes the coroutine.

### 2. Coroutines vs. Generators
Originally, async was implemented using generators (`yield from`). Modern `async def` coroutines are a dedicated type in Python. They don't run when called; they return a **coroutine object** that must be scheduled on the loop.

### 3. Task Lifecycle
A `Task` is a wrapper for a coroutine that schedules it to run on the event loop.
- **`asyncio.create_task()`**: Submits the coroutine to the loop and returns immediately.
- **`await task`**: Suspends the current coroutine until the task is complete.

## Key Concepts (Expert Depth)

### The Thread Pool Executor
If you have a synchronous, blocking library (like `requests` or `os.read`), it will **block the entire event loop**.
- **Solution**: Use `loop.run_in_executor(None, sync_func)`. This runs the blocking function in a separate thread without stopping the loop's concurrency.

### Context Vars
Since async tasks share a single thread, traditional thread-local storage doesn't work. Python uses `contextvars` to manage state (like request IDs or trace headers) across different coroutines in the same thread.

### Event Loop Alternatives
Standard `asyncio` is fast, but **`uvloop`** (built on `libuv`, the same engine powering Node.js) can make Python async 2-4x faster by replacing the core event loop.

## When To Use It
- High-concurrency I/O (Web servers, scrapers, chat apps).
- Orchestrating multiple outgoing API calls.

## When NOT To Use It
- **CPU-bound tasks**: Calculating primes or processing images in an `async def` will freeze your entire application. Use `multiprocessing`.
- **Simple synchronous logic**: The overhead of the event loop isn't worth it for a script that just reads one small file.

## Tradeoffs
- **Viral Nature**: Once you start using async, your entire call stack must be async ("Function Coloring" problem).
- **Debugging**: Stack traces in async code can be fragmented and hard to read.
- **Library Compatibility**: You must use async-compatible drivers (e.g., `motor` for MongoDB, `httpx` for HTTP).

## Interview Angles
- **What happens if you block the loop?**: Explain that all other pending tasks (including other users' requests) will pause until the blocking task finishes.
- **Async vs. Multiprocessing**: Async is for **I/O-bound** (waiting); Multiprocessing is for **CPU-bound** (calculating).
- **`gather` vs `wait`**: `asyncio.gather` returns results in order; `asyncio.wait` gives more control over timeouts and partial completion.

## Code Example: Running Sync in Async
```python
import asyncio
import time
from concurrent.futures import ThreadPoolExecutor

def blocking_io():
    # This would normally freeze the event loop
    print("Starting blocking task...")
    time.sleep(2)
    return "Blocking Task Complete"

async def async_task(id):
    print(f"Task {id} starting...")
    await asyncio.sleep(1)
    print(f"Task {id} finished.")

async def main():
    loop = asyncio.get_running_loop()
    
    # Run blocking I/O in a thread pool so we don't freeze the loop
    with ThreadPoolExecutor() as pool:
        # Run the blocking task and the async tasks concurrently
        blocking_future = loop.run_in_executor(pool, blocking_io)
        async_tasks = [async_task(i) for i in range(3)]
        
        results = await asyncio.gather(blocking_future, *async_tasks)
        print(results)

asyncio.run(main())
```

## Further Reading
- [Inside the Python Event Loop](https://hackernoon.com/a-limit-to-pythons-asyncio-performance-4f0f081c70e)
- [uvloop: Making Python Networking Great Again](https://magic.io/blog/uvloop-blazing-fast-python-networking/)
