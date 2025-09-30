## WebSockets & Real‑Time Communication

WebSockets provide full‑duplex communication between the client and the server, enabling real‑time features such as chat applications, dashboards and notifications.  FastAPI builds on Starlette’s WebSocket support to make these patterns easy to implement.

### Installing the `websockets` Library

To use WebSockets, ensure the `websockets` library is installed.  When working in a virtual environment, install it with pip:

```bash
pip install websockets
```

The official documentation notes that you should activate your virtual environment and install the `websockets` package before implementing WebSocket routes【821687897297731†L260-L269】.

### Creating a WebSocket Endpoint

Define a function using the `@app.websocket()` decorator and declare a parameter of type `WebSocket`.  You can then accept connections and exchange messages using `receive_text()` and `send_text()`.  Here’s an example chat endpoint【821687897297731†L299-L349】:

```python
from fastapi import FastAPI, WebSocket
from fastapi.responses import HTMLResponse

app = FastAPI()

html = """
<!DOCTYPE html>
<html>
    <head>
        <title>Chat</title>
    </head>
    <body>
        <h1>WebSocket Chat</h1>
        <form action="" onsubmit="sendMessage(event)">
            <input type="text" id="messageText" autocomplete="off"/>
            <button>Send</button>
        </form>
        <ul id='messages'>
        </ul>
        <script>
            var ws = new WebSocket("ws://localhost:8000/ws");
            ws.onmessage = function(event) {
                var messages = document.getElementById('messages');
                var message = document.createElement('li');
                var content = document.createTextNode(event.data);
                message.appendChild(content);
                messages.appendChild(message);
            };
            function sendMessage(event) {
                var input = document.getElementById("messageText");
                ws.send(input.value);
                input.value = '';
                event.preventDefault();
            }
        </script>
    </body>
</html>
"""

@app.get("/")
async def get():
    return HTMLResponse(html)

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    while True:
        data = await websocket.receive_text()
        await websocket.send_text(f"Message text was: {data}")
```

In the above example, a simple HTML client opens a WebSocket connection to `/ws`, sends messages typed into an input box and displays messages it receives from the server【821687897297731†L299-L349】.  The server accepts the connection with `await websocket.accept()`, then continually receives text and sends back a confirmation message【821687897297731†L340-L349】.

### Production Considerations

In production, you would typically connect to a WebSocket endpoint from a frontend built with a framework like React or Vue, or from a native mobile app【821687897297731†L272-L285】.  The example above uses an inline HTML client purely for demonstration.  To handle multiple users, rooms or authentication, you may need a more sophisticated architecture or a separate messaging broker.

### Receiving Different Types of Data

FastAPI’s `WebSocket` class can send and receive text, binary data and JSON.  Use `receive_json()` and `send_json()` when working with structured messages, and ensure the client library matches the server’s expectations.

### Handling Disconnections

Clients may disconnect unexpectedly.  Wrap your receive/send loop in a `try/except` block to catch `WebSocketDisconnect` exceptions and perform cleanup (e.g. removing the client from a list of connected clients).  See the official documentation for a full example of managing multiple WebSocket connections.