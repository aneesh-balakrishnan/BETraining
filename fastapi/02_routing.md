## Path Operations & Routing

FastAPI organizes your API around **paths** and **operations**.  A path is the part of the URL after the domain name.  For example, in `https://example.com/items/foo` the path is `/items/foo`【227776352057138†L336-L342】.  Paths are sometimes called endpoints or routes.  An **operation** refers to the HTTP method (GET, POST, PUT, DELETE, etc.) used with a particular path【227776352057138†L344-L353】.

### Path Operation Decorators

FastAPI uses decorators such as `@app.get()`, `@app.post()`, `@app.put()`, `@app.delete()` and others to map functions to specific paths and HTTP methods.  For example:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Hello World"}
```

The decorator `@app.get("/")` tells FastAPI that the `root()` function will handle requests to the path `/` using the GET method【227776352057138†L374-L385】.  You can use other decorators like `@app.post()`, `@app.put()`, `@app.delete()` and more to handle different HTTP methods【227776352057138†L380-L389】.

### Path Parameters

Paths can include variables that capture part of the URL and pass it to your function.  Declare a path parameter by including it in braces:

```python
@app.get("/items/{item_id}")
async def read_item(item_id: str):
    return {"item_id": item_id}
```

When the client requests `/items/foo`, FastAPI passes the string `"foo"` as the `item_id` argument and includes it in the response【227776352057138†L464-L490】.  You can specify a type for the parameter, and FastAPI will convert and validate the input:

```python
@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return {"item_id": item_id}
```

If the user accesses `/items/3`, the value of `item_id` will be the integer `3`【227776352057138†L495-L526】.  If the user provides a non‑numeric value (e.g. `/items/foo`) FastAPI will return a validation error.

### Query Parameters

Query parameters allow you to send additional data on the URL after the `?`.  FastAPI automatically reads query parameters and injects them into your function.  You can declare default values to make them optional:

```python
@app.get("/items/")
async def list_items(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}
```

A request to `/items/?skip=5&limit=20` will produce the response `{"skip": 5, "limit": 20}`.

### Request Bodies

For creating or updating resources, you often need to receive a JSON payload.  FastAPI uses Pydantic models to define the shape of the data and automatically validate it.  See the next chapter for details on data models.