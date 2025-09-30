## Background Tasks

Sometimes you need to perform work after sending a response to the client.  Examples include sending email notifications or processing files.  FastAPI provides a **BackgroundTasks** class for these use cases.

### When to Use Background Tasks

Background tasks run after the response is returned to the client.  They are ideal for operations where the client should not have to wait for completion, such as:

- Sending confirmation emails after a user performs an action
- Kicking off file processing (e.g. resizing images) that might take several seconds
- Logging or notification jobs

FastAPI describes background tasks as being useful for work the client does not need to wait for【809223472194442†L256-L270】.

### Defining a Background Task

To add a background task to an endpoint:

1. Import `BackgroundTasks` from `fastapi` and declare a parameter of that type in your path operation function.
2. Define a task function (it can be a normal `def` or an `async` function).  The task receives any parameters you will pass when scheduling it.
3. Inside your endpoint, call `background_tasks.add_task(task_function, *args, **kwargs)` to schedule the task【809223472194442†L273-L349】.

Example:

```python
from fastapi import FastAPI, BackgroundTasks

app = FastAPI()

def write_notification(email: str, message: str = ""):
    with open("log.txt", mode="w") as email_file:
        content = f"notification for {email}: {message}"
        email_file.write(content)

@app.post("/send-notification/{email}")
async def send_notification(email: str, background_tasks: BackgroundTasks):
    background_tasks.add_task(write_notification, email, message="some notification")
    return {"message": "Notification sent in the background"}
```

FastAPI will create the `BackgroundTasks` instance and pass it into your endpoint.  The task function writes to a file (simulating an email) after the response is sent【809223472194442†L273-L350】.

### Dependencies and Background Tasks

You can also use `BackgroundTasks` inside dependencies.  FastAPI will merge multiple tasks and run them after the response is returned.  For example:

```python
from typing import Annotated
from fastapi import FastAPI, Depends, BackgroundTasks

app = FastAPI()

def write_log(message: str):
    with open("log.txt", mode="a") as log:
        log.write(message)

def get_query(background_tasks: BackgroundTasks, q: str | None = None):
    if q:
        background_tasks.add_task(write_log, f"found query: {q}\n")
    return q

@app.post("/items/{email}")
async def send_email(email: str, background_tasks: BackgroundTasks, q: Annotated[str, Depends(get_query)]):
    background_tasks.add_task(write_log, f"message to {email}\n")
    return {"message": "Email scheduled"}
```

FastAPI will ensure that tasks from both the endpoint and the dependency run after the response【809223472194442†L360-L397】.

### Caveats

Background tasks are executed in the same process as your application.  They are suitable for lightweight work but should not be used for long‑running or CPU‑intensive jobs.  For more robust background processing, consider using a task queue such as Celery or RQ.