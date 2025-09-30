## Data Models & Validation

When designing APIs, you often need to accept complex JSON payloads and return structured data.  FastAPI uses **Pydantic** models to declare the expected structure of request bodies and response data.  Pydantic reads the body as JSON, converts types, validates data and raises clear errors if something is wrong.

### Defining a Model

Create a class that inherits from `pydantic.BaseModel` and declare attributes with type hints.  Optional fields can have default values (for optional parameters use `None` as the default).  For example:

```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None
```

When you use this model as a parameter in a path operation, FastAPI will:

1. Read the body of the request as JSON.
2. Convert types (e.g. strings to floats) as necessary.
3. Validate the data; if validation fails, FastAPI will return a clear error describing which fields are invalid【585029734399770†L441-L455】.
4. Provide the validated data to your function as an instance of `Item`【585029734399770†L441-L455】.
5. Generate JSON Schema definitions for your model and include them in the automatic API docs【585029734399770†L441-L457】.

### Using the Model in an Endpoint

Declare your Pydantic model as the type of a parameter in a function.  FastAPI will treat the model instance as the request body:

```python
from fastapi import FastAPI

app = FastAPI()

@app.post("/items/")
async def create_item(item: Item):
    # `item` is an instance of your Pydantic model with validated data
    return item
```

If the client sends a JSON object like:

```json
{
  "name": "Foo",
  "price": 45.2,
  "description": "An optional description",
  "tax": 3.5
}
```

FastAPI will parse it into an `Item` instance.  If optional fields such as `description` or `tax` are omitted, they will default to `None`【585029734399770†L374-L389】.

### Advantages of Pydantic Models

- **Validation** – invalid inputs are rejected automatically and clients receive clear error messages【585029734399770†L441-L455】.
- **Type hints & editor support** – inside your function you get auto‑completion and type checking because the parameter is a model instance.
- **Documentation** – FastAPI exposes your model’s JSON Schema in the generated API docs, so consumers know exactly what to send and receive【585029734399770†L441-L457】.
- **Reusability** – you can reuse the same model for both requests and responses or nest models within other models for complex data structures.

### Nested Models and Lists

Pydantic supports nested models and lists.  For example:

```python
class Address(BaseModel):
    city: str
    state: str

class User(BaseModel):
    username: str
    email: str
    address: Address
    tags: list[str] = []
```

By nesting models, you can express deeply nested JSON bodies with validation at every level.  If you need to receive multiple objects in one request, you can declare a list of models.