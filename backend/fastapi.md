# FastAPI

> High-performance, type-safe API development with Python.

## Prerequisites
- [Async/Await](../python/async-await.md)
- [Python Decorators](../python/decorators.md)
- [REST API Design](../backend/rest-api-design.md)

## What Is It?
**FastAPI** is a modern web framework that leverages Python's type hints to provide automatic data validation, serialization, and interactive documentation. It is built on top of **Starlette** (ASGI toolkit) and **Pydantic** (data validation).

## Why Does It Exist?
Traditional frameworks like Flask and Django were built before Python had native support for `async` and type hints. FastAPI was designed from the ground up to be:
1.  **Fast**: Performance comparable to NodeJS and Go.
2.  **Type-Safe**: Reduces developer errors via Pydantic and static analysis.
3.  **Self-Documenting**: Generates OpenAPI (Swagger) specs automatically.

## How It Works: The Expert View

### 1. ASGI vs. WSGI
- **WSGI (Flask/Django)**: Synchronous. One request per thread.
- **ASGI (FastAPI/Starlette)**: Asynchronous. Handles multiple concurrent connections on a single thread via an event loop (Uvicorn).

### 2. Pydantic v2 (The Core)
FastAPI uses **Pydantic** for data handling. Pydantic v2 is rewritten in **Rust**, making serialization and validation 10x-50x faster than v1. When you define a `BaseModel`, FastAPI uses it to:
- Validate incoming JSON.
- Generate the JSON Schema for documentation.
- Serialize the output response.

### 3. Dependency Injection (DI) System
FastAPI's DI system is one of its most powerful features. It allows you to define shared logic (Auth, DB sessions, Config) as "dependencies" that can be injected into any route.
- **Yield Dependencies**: Using `yield` allows for setup and teardown logic (e.g., opening and closing a DB connection) in a single function.

### 4. Middleware Stack
FastAPI handles middleware via Starlette. Middleware wraps the entire application, allowing you to process requests before they hit routes and responses before they leave.

## Key Concepts (Expert Depth)

### Concurrency: `async def` vs `def`
- **`async def`**: Runs on the event loop. Use for I/O bound tasks (DB calls, external APIs).
- **`def`**: FastAPI runs these in a **separate thread pool** to avoid blocking the event loop. Use for CPU-bound tasks or when using synchronous libraries (like `requests` or `psycopg2`).

### Background Tasks
FastAPI includes a simple `BackgroundTasks` class that allows you to schedule a function to run *after* returning the response. For more complex needs, use a Message Queue like Celery.

## When To Use It
- Building high-performance microservices.
- When you need a strictly typed contract between frontend and backend.
- When your app is I/O intensive.

## Tradeoffs
- **Smaller Ecosystem**: Compared to Django, you'll need to manually piece together things like Admin panels or complex ORM integrations.
- **Async Complexity**: Requires a solid understanding of Python's `asyncio` to avoid common pitfalls (like accidentally blocking the loop).

## Interview Angles
- **How does FastAPI handle validation?**: Discuss Pydantic and how it uses Python type hints at runtime.
- **Explain Dependency Injection in FastAPI**: Mention how it promotes DRY code and makes testing easier (by overriding dependencies with mocks).
- **Middleware vs. Dependencies**: When to use which? Middleware is for global concerns (CORS, Logging); Dependencies are for route-specific logic (Auth, DB).

## Code Example: Expert Dependency & Validation
```python
from fastapi import FastAPI, Depends, HTTPException, status
from pydantic import BaseModel, Field, EmailStr
from typing import Annotated

app = FastAPI()

# Pydantic model with advanced validation
class UserCreate(BaseModel):
    username: str = Field(..., min_length=3, max_length=20)
    email: EmailStr
    age: int = Field(..., gt=0, lt=150)

# Dependency with teardown
async def get_db():
    db = {"session": "active"}
    try:
        yield db
    finally:
        print("Closing DB session")

# Injected dependency
@app.post("/users/", status_code=status.HTTP_201_CREATED)
async def create_user(
    user: UserCreate, 
    db: Annotated[dict, Depends(get_db)]
):
    # Logic using db and validated user
    return {"username": user.username, "db_status": db["session"]}
```

## Further Reading
- [FastAPI: Custom Middleware](https://fastapi.tiangolo.com/tutorial/middleware/)
- [Pydantic v2: What's New?](https://docs.pydantic.dev/2.0/blog/pydantic-v2-final/)
- [FastAPI Performance Benchmarks](https://www.techempower.com/benchmarks/#section=test&runid=7464e520-0dc2-473d-bd29-db0e339ca2a5&hw=ph&test=query&l=zijzen-sf)
