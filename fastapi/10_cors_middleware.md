## CORS & Middleware

### Cross‑Origin Resource Sharing (CORS)

When a frontend running on a different domain or port needs to call your API, browsers enforce the Same‑Origin Policy.  **CORS** is a mechanism that allows you to specify which origins are permitted to make requests to your API.  Without proper CORS configuration, browsers will block cross‑origin calls.

FastAPI provides a middleware to handle CORS automatically.  To enable it, import `CORSMiddleware`, define a list of allowed origins, and add the middleware to your app:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

origins = [
    "http://localhost.tiangolo.com",
    "https://localhost.tiangolo.com",
    "http://localhost",
    "http://localhost:8080",
]

app.add_middleware(
    CORSMiddleware,
    allow_origins=origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.get("/")
async def main():
    return {"message": "Hello World"}
```

The allowed origins can also be a wildcard (`"*"`), but this will disable credentials support.  Explicitly listing origins is recommended【482623150861861†L295-L304】.  You can also customise allowed HTTP methods and headers【482623150861861†L305-L340】.  The default CORS settings in Starlette are restrictive, so you must specify what you want to allow【482623150861861†L346-L370】.

### CORS Middleware Arguments

The CORS middleware accepts several parameters【482623150861861†L351-L369】:

- `allow_origins`: list of origins permitted to make requests.  Use `['*']` to allow any origin.
- `allow_methods`: list of HTTP methods allowed for cross‑origin requests.  Defaults to `['GET']` but `['*']` allows all standard methods.
- `allow_headers`: list of headers clients can send.  Defaults to an empty list; `['*']` allows all headers.
- `allow_credentials`: whether to allow cookies or authorization headers.  Defaults to `False`; set to `True` when necessary.
- `expose_headers`: list of response headers that browsers are allowed to access.
- `max_age`: time in seconds that browsers should cache CORS responses.

Be careful when setting `allow_credentials=True`; you cannot use wildcards for origins, methods or headers in that case【482623150861861†L351-L369】.

### Writing Custom Middleware

Middleware are functions that wrap your application to run code before and/or after every request.  They are useful for tasks like logging, timing and modifying responses.  Create middleware with the `@app.middleware("http")` decorator.  FastAPI will call your middleware with the request and a `call_next` function.  Call `await call_next(request)` to get the response, then modify it as needed:

```python
import time
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    start_time = time.perf_counter()
    response = await call_next(request)
    process_time = time.perf_counter() - start_time
    response.headers["X-Process-Time"] = str(process_time)
    return response
```

This example measures how long it takes to process a request and adds the result as an `X‑Process‑Time` header【704437622058724†L320-L344】.  You can chain multiple middlewares; each one wraps the previous one.  The last added middleware runs first on incoming requests and last on outgoing responses【704437622058724†L353-L371】.

For more advanced middleware (e.g. authentication, response caching or rate limiting), refer to Starlette’s middleware classes or third‑party packages.