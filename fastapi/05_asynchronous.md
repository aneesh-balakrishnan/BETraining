## Asynchronous Programming

FastAPI fully supports Python’s asynchronous programming features (`async`/`await`).  Understanding when and why to use asynchronous code will help you write efficient APIs that make the most of your server’s resources.

### Asynchronous vs. Synchronous

Modern versions of Python support coroutines using the `async` and `await` syntax.  Asynchronous code allows a program to start a slow I/O operation (such as reading from disk or waiting for data over the network) and then do other work while waiting【734757595450649†L350-L369】.  The program periodically checks to see if the I/O operation has completed and then resumes where it left off【734757595450649†L360-L388】.

This is different from synchronous (or sequential) code where the program waits for each operation to finish before continuing.  Asynchronous code is particularly useful for I/O‑bound tasks (network requests, database queries, file operations), because the CPU can perform other work while waiting for responses【734757595450649†L367-L381】.

### Concurrency and Parallelism

Concurrency means that multiple tasks can progress over time by interleaving their execution.  In asynchronous programs, tasks yield control whenever they await an I/O operation, allowing other tasks to run.  Concurrency is not the same as parallelism; parallelism involves multiple CPU cores running code simultaneously.  Asynchronous programming provides concurrency on a single thread and can dramatically increase throughput for I/O‑heavy applications【734757595450649†L395-L399】.

### Writing Async Endpoints

In FastAPI, you can declare a path operation function as asynchronous by using `async def`.  For example:

```python
@app.get("/items/{item_id}")
async def read_item(item_id: int):
    data = await fetch_data(item_id)  # fetch_data performs an async I/O operation
    return data
```

If your endpoint does not await any I/O operations (e.g. pure computation), using a normal synchronous function (`def`) is acceptable and sometimes preferable.  Do not add `async` unless you actually await something; extra context switches add overhead.

### Using Async Libraries

When performing database queries, HTTP requests or other I/O inside an async function, ensure that the libraries you use support asyncio (e.g. `httpx` instead of `requests`).  If you call a blocking function inside an async endpoint, it will block the entire event loop and defeat the purpose of using asynchronous code.