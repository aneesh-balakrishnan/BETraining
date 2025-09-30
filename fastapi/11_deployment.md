## Deployment & Running

### Development Server

While developing your API, you can run it using Uvicorn and enable automatic reloads on code changes.  Assuming your application instance is named `app` in the file `main.py`, start the server with:

```bash
uvicorn main:app --reload
```

Uvicorn will serve your application at `http://127.0.0.1:8000` and watch for changes, restarting automatically when code is updated【227776352057138†L228-L244】.  This is convenient for local development but should not be used in production.

### Production Considerations

In production, run your application with one or more worker processes behind a process manager.  Two common options are:

* **Gunicorn with Uvicorn workers** – install `gunicorn` and run:

  ```bash
  gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app
  ```

  This starts four worker processes using Uvicorn’s worker class.  Adjust the number of workers based on your server’s CPU cores.

* **uvicorn --workers** – starting with recent versions, Uvicorn supports multiple worker processes directly:

  ```bash
  uvicorn main:app --workers 4
  ```

Regardless of the chosen server, always run behind a reverse proxy (e.g. Nginx or Apache) to terminate HTTPS and handle load balancing.

### Environment Variables

Store secrets (database passwords, tokens) and configuration outside your code.  Use environment variables and a library like Pydantic’s `BaseSettings` to read them safely.

### Containerisation and Cloud

FastAPI apps deploy well as Docker containers.  Use multi‑stage builds to compile dependencies and copy your code.  For example:

```Dockerfile
FROM python:3.11-slim as builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

CMD ["uvicorn", "main:app", "--workers", "4", "--host", "0.0.0.0", "--port", "80"]
```

Push the image to a registry and deploy it on your favourite cloud provider’s container service (AWS ECS, Azure App Service, Google Cloud Run, etc.).

### Monitoring and Health Checks

Consider adding health‑check endpoints (e.g. `/health`) and use monitoring tools to track uptime and performance.  Libraries like Prometheus and metrics middleware can help you observe your service in production.