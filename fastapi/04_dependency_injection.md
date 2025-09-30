## Dependency Injection

FastAPI includes a powerful but simple **dependency injection** system.  Dependency injection allows your path functions to declare requirements (dependencies) and have FastAPI provide them automatically.  This is useful for sharing database sessions, enforcing security, applying common query parameters and avoiding repetition.

### Why Dependency Injection?

Dependency injection lets you declare that your function needs something in order to run, and FastAPI will create or provide it for you.  According to the official documentation, dependency injection helps when you need to:

* Share logic across multiple endpoints (e.g. common query parameters or headers).
* Share database connections or sessions.
* Enforce security, authentication or role requirements【967445477357742†L261-L276】.
* Reduce code repetition【967445477357742†L273-L279】.

### Creating a Dependency

A dependency is just a callable (function, class or generator) that can take the same types of parameters as a path operation function.  The example below defines a dependency called `common_parameters` that returns a dictionary of query parameters:

```python
from typing import Annotated
from fastapi import Depends, FastAPI

app = FastAPI()

async def common_parameters(q: str | None = None, skip: int = 0, limit: int = 100):
    return {"q": q, "skip": skip, "limit": limit}

@app.get("/items/")
async def read_items(commons: Annotated[dict, Depends(common_parameters)]):
    return commons

@app.get("/users/")
async def read_users(commons: Annotated[dict, Depends(common_parameters)]):
    return commons
```

Here, the `common_parameters` function defines three optional query parameters: `q`, `skip` and `limit`.  In the path operation decorators, the `commons` parameter is annotated as `Depends(common_parameters)`.  FastAPI calls `common_parameters()` for each request, passing along any matching query parameters, and then injects the returned dictionary into `commons`【967445477357742†L291-L334】.

You can reuse the same dependency across multiple routes to avoid duplication.  The dependency itself can perform arbitrary logic—open a database connection, validate a token, or raise an exception if the user is unauthorized.

### Using Dependencies Without `Annotated`

Prior to Python 3.10, you can omit `Annotated` and simply declare the parameter as:

```python
@app.get("/items/")
async def read_items(commons: dict = Depends(common_parameters)):
    return commons

@app.get("/users/")
async def read_users(commons: dict = Depends(common_parameters)):
    return commons
```

The functionality is the same; `Annotated` just makes the code more explicit and avoids type conflicts【967445477357742†L365-L375】.

### Sharing Database Sessions

A common use case for dependencies is to provide a database session or connection.  Define a function that yields a session (and closes it afterward) and use `Depends()` to inject it into your endpoints.  See the “Working with Databases” chapter for a full example.

### Dependency Injection in Sub‑Dependencies

Dependencies can depend on other dependencies.  FastAPI automatically resolves and provides them.  This allows you to build complex trees of functionality (e.g. authentication depends on retrieving the user from the database which depends on getting a session).