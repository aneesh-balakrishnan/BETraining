## Security & Authentication

Protecting your API endpoints is critical.  FastAPI offers several tools to implement authentication schemes such as OAuth2.  This chapter introduces the basics of securing routes using bearer tokens.

### OAuth2 Password Flow

Consider a scenario where your frontend (perhaps on a different domain) needs to authenticate with your backend using a username and password.  FastAPI recommends using OAuth2 with the **password** flow and bearer tokens.  This allows the backend to issue a token after verifying credentials and the frontend to use that token for subsequent requests【503013398898392†L260-L270】【503013398898392†L392-L417】.

### Using `OAuth2PasswordBearer`

FastAPI provides the `OAuth2PasswordBearer` class to implement the bearer token mechanism.  It creates a dependency that extracts and validates an authorization token from the `Authorization` header.  To use it:

```python
from typing import Annotated
from fastapi import FastAPI, Depends
from fastapi.security import OAuth2PasswordBearer

app = FastAPI()

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.get("/items/")
async def read_items(token: Annotated[str, Depends(oauth2_scheme)]):
    return {"token": token}
```

Here, `tokenUrl="token"` specifies the URL where clients should send their username and password to obtain a token.  When a request reaches `/items/`, FastAPI will call the `oauth2_scheme` dependency to read the bearer token from the header and pass it to the function parameter【503013398898392†L286-L299】.

### Installing `python‑multipart`

If you install FastAPI without the `[standard]` extras, you must manually install the `python‑multipart` package because OAuth2 uses form data for submitting credentials【503013398898392†L336-L347】.  To install it:

```bash
pip install python-multipart
```

### How the Password Flow Works

After the user enters their username and password in the frontend and submits them to the token endpoint, the backend performs the following steps【503013398898392†L407-L428】:

1. Verify the credentials.
2. If valid, generate a **token** (often a JWT or opaque string) with an expiration time.
3. Return the token to the client.
4. The client stores the token and includes it in the `Authorization: Bearer <token>` header for subsequent requests【503013398898392†L407-L428】.

Inside FastAPI, the `oauth2_scheme` dependency extracts this bearer token, allowing you to use it to identify the current user or verify permissions.

### Notes and Best Practices

- A bearer token is the recommended option for most applications【503013398898392†L431-L445】.  It is a single string that acts as a temporary credential and can expire, reducing the risk of long‑term misuse.
- For more complex needs (e.g. refresh tokens, scopes, hashed passwords), refer to the later security chapters and the official documentation.
- Always use HTTPS in production to protect credentials and tokens during transmission.