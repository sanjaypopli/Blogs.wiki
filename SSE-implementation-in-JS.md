**Server-Sent Events (SSE)** in React (or any frontend) is a way to **receive automatic, real-time updates from the server over a single persistent HTTP connection** — without repeatedly polling or using WebSockets.

---

### 🔹 1. What SSE is

* **Protocol:** Built on top of standard HTTP.
* **Direction:** One-way — server → client.
* **Use case:** Real-time notifications, stock updates, live logs, progress updates, etc.
* **Transport:** Keeps an open connection using `text/event-stream`.

---

### 🔹 2. How the Browser Handles It

Browsers natively support SSE via the **`EventSource` API**.

Example (vanilla JS):

```js
const source = new EventSource('/api/events');

source.onmessage = (event) => {
  console.log('Message from server:', event.data);
};

source.onerror = (error) => {
  console.error('SSE error:', error);
};
```

This keeps a connection open and automatically reconnects if dropped.

---

### 🔹 3. How It Fits in React

In React, you typically:

* Create the `EventSource` when a component mounts.
* Clean it up when the component unmounts.

Example:

```jsx
import { useEffect, useState } from "react";

function LiveFeed() {
  const [messages, setMessages] = useState([]);

  useEffect(() => {
    const source = new EventSource("/api/events");

    source.onmessage = (event) => {
      const newMessage = JSON.parse(event.data);
      setMessages((prev) => [...prev, newMessage]);
    };

    source.onerror = (err) => {
      console.error("SSE error:", err);
      source.close();
    };

    return () => {
      source.close(); // Cleanup on unmount
    };
  }, []);

  return (
    <div>
      <h2>Live Feed</h2>
      <ul>
        {messages.map((msg, i) => (
          <li key={i}>{msg.text}</li>
        ))}
      </ul>
    </div>
  );
}

export default LiveFeed;
```

## 🧪 Test File: `LiveFeed.test.jsx`

```jsx
import { render, screen, act, cleanup } from "@testing-library/react";
import LiveFeed from "./LiveFeed";

// Mock EventSource globally
class MockEventSource {
  constructor(url) {
    this.url = url;
    this.onmessage = null;
    this.onerror = null;
    this.readyState = 1;
  }

  sendMessage(data) {
    if (this.onmessage) {
      this.onmessage({ data: JSON.stringify(data) });
    }
  }

  triggerError(error) {
    if (this.onerror) {
      this.onerror(error);
    }
  }

  close() {
    this.readyState = 2; // CLOSED
  }
}

beforeAll(() => {
  global.EventSource = MockEventSource;
});

afterEach(() => {
  cleanup();
  jest.clearAllMocks();
});

describe("LiveFeed Component (SSE)", () => {
  test("renders heading", () => {
    render(<LiveFeed />);
    expect(screen.getByText("Live Feed")).toBeInTheDocument();
  });

  test("connects to the correct SSE endpoint", () => {
    const spy = jest.spyOn(global, "EventSource");
    render(<LiveFeed />);
    expect(spy).toHaveBeenCalledWith("/api/events");
  });

  test("displays messages received from SSE", async () => {
    const mockSource = new MockEventSource("/api/events");
    global.EventSource = jest.fn(() => mockSource);

    render(<LiveFeed />);

    await act(() => {
      mockSource.sendMessage({ text: "Hello SSE" });
    });

    expect(await screen.findByText("Hello SSE")).toBeInTheDocument();
  });

  test("closes EventSource on unmount", () => {
    const closeMock = jest.fn();
    MockEventSource.prototype.close = closeMock;

    const { unmount } = render(<LiveFeed />);
    unmount();

    expect(closeMock).toHaveBeenCalled();
  });

  test("handles SSE error and closes connection", () => {
    const closeMock = jest.fn();
    MockEventSource.prototype.close = closeMock;

    const mockSource = new MockEventSource("/api/events");
    global.EventSource = jest.fn(() => mockSource);

    render(<LiveFeed />);

    act(() => {
      mockSource.triggerError(new Error("SSE failed"));
    });

    expect(closeMock).toHaveBeenCalled();
  });
});
```

---

### 🔹 4. Server Side (Example in Node.js / Express)

```js
import express from "express";

const app = express();

app.get("/api/events", (req, res) => {
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");
  res.setHeader("Connection", "keep-alive");

  // Send an initial message
  res.write(`data: ${JSON.stringify({ text: "Connection established" })}\n\n`);

  // Send messages periodically
  const interval = setInterval(() => {
    res.write(`data: ${JSON.stringify({ text: "Ping at " + new Date().toISOString() })}\n\n`);
  }, 3000);

  // Handle client disconnect
  req.on("close", () => {
    clearInterval(interval);
    res.end();
  });
});

app.listen(4000, () => console.log("SSE server running on port 4000"));
```

---

### 🔹 5. SSE vs WebSockets

| Feature        | SSE                       | WebSockets                       |
| -------------- | ------------------------- | -------------------------------- |
| Direction      | One-way (server → client) | Two-way                          |
| Protocol       | HTTP                      | Custom TCP                       |
| Auto-reconnect | Built-in                  | Manual                           |
| Binary data    | No (text only)            | Yes                              |
| Simplicity     | Easier                    | More setup                       |
| Use case       | Live updates, logs        | Chat, gaming, bidirectional data |

---

### 🔹 6. Tips

* Use **CORS headers** if React (frontend) and server are on different origins.
* The **connection stays open**, so avoid using frameworks that buffer responses.
* Some reverse proxies (like Nginx) may need `proxy_buffering off` for SSE.
* In Next.js, use **Route Handlers (App Router)** to stream SSE responses.

---


## 🧩 Implementation using custom hook — `useEventSource.js`

This version supports:

* **Default `"message"` event**
* **Custom event types** (`eventHandlers` option)
* **Automatic JSON parsing**
* **Connection state and cleanup**

This is useful when your server sends multiple event types like:

```bash
event: userUpdate
data: {"id":1,"name":"John"}

event: systemAlert
data: {"text":"Server rebooted"}
```


```jsx
import { useEffect, useState, useRef } from "react";

/**
 * Custom React hook for Server-Sent Events (SSE)
 *
 * @param {string} url - The SSE endpoint
 * @param {object} options
 * @param {boolean} [options.parseJson=true] - Auto parse incoming data as JSON
 * @param {object} [options.eventHandlers] - Map of custom event handlers, e.g. { userUpdate: fn }
 * @param {function} [options.onError] - Callback for errors
 *
 * @returns {{ data: any[], error: any, connected: boolean }}
 */
export function useEventSource(
  url,
  { parseJson = true, eventHandlers = {}, onError } = {}
) {
  const [data, setData] = useState([]);
  const [error, setError] = useState(null);
  const [connected, setConnected] = useState(false);
  const eventSourceRef = useRef(null);

  useEffect(() => {
    if (!url) return;

    const source = new EventSource(url);
    eventSourceRef.current = source;
    setConnected(true);

    // Default message event
    source.onmessage = (event) => {
      try {
        const payload = parseJson ? JSON.parse(event.data) : event.data;
        setData((prev) => [...prev, payload]);
      } catch (err) {
        console.error("Failed to parse SSE message", err);
      }
    };

    // Register custom event handlers
    Object.entries(eventHandlers).forEach(([eventName, handler]) => {
      source.addEventListener(eventName, (event) => {
        try {
          const payload = parseJson ? JSON.parse(event.data) : event.data;
          handler(payload);
        } catch (err) {
          console.error(`Failed to parse custom SSE event '${eventName}'`, err);
        }
      });
    });

    // Error handling
    source.onerror = (err) => {
      setError(err);
      setConnected(false);
      if (onError) onError(err);
      source.close();
    };

    return () => {
      source.close();
      setConnected(false);
    };
  }, [url, parseJson, onError, JSON.stringify(Object.keys(eventHandlers))]);

  return { data, error, connected };
}
```

---

## 🧩 Example Usage — `LiveFeed.jsx`

```jsx
import { useEventSource } from "./useEventSource";

export default function LiveFeed() {
  const { data, connected, error } = useEventSource("/api/events", {
    eventHandlers: {
      userUpdate: (user) => console.log("User updated:", user),
      systemAlert: (alert) => alertUser(alert.text),
    },
  });

  function alertUser(msg) {
    alert("⚠️ " + msg);
  }

  return (
    <div>
      <h2>
        Live Feed {connected ? <span>🟢</span> : <span>🔴</span>}
      </h2>
      {error && <p style={{ color: "red" }}>Error: {error.message}</p>}

      <ul>
        {data.map((item, i) => (
          <li key={i}>{item.text}</li>
        ))}
      </ul>
    </div>
  );
}
```

---

## 🧪 Example Server (Express.js)

```js
import express from "express";
const app = express();

app.get("/api/events", (req, res) => {
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");
  res.setHeader("Connection", "keep-alive");

  res.write(`data: ${JSON.stringify({ text: "Connected!" })}\n\n`);

  setTimeout(() => {
    res.write(`event: userUpdate\ndata: ${JSON.stringify({ id: 1, name: "John" })}\n\n`);
  }, 2000);

  setTimeout(() => {
    res.write(`event: systemAlert\ndata: ${JSON.stringify({ text: "Server restarted" })}\n\n`);
  }, 4000);

  req.on("close", () => res.end());
});

app.listen(4000, () => console.log("SSE server running on port 4000"));
```

---

## 🧪 Test Cases for Custom Events

**`useEventSource.test.js`**

```jsx
import { renderHook, act } from "@testing-library/react";
import { useEventSource } from "./useEventSource";

class MockEventSource {
  constructor(url) {
    this.url = url;
    this.listeners = {};
  }
  addEventListener(type, cb) {
    this.listeners[type] = cb;
  }
  dispatch(type, data) {
    const event = { data: JSON.stringify(data) };
    if (this.listeners[type]) this.listeners[type](event);
  }
  close() {}
}

describe("useEventSource - custom events", () => {
  beforeEach(() => {
    global.EventSource = MockEventSource;
  });

  test("handles custom event types", () => {
    const handler = jest.fn();
    const mock = new MockEventSource("/api/events");
    global.EventSource = jest.fn(() => mock);

    renderHook(() =>
      useEventSource("/api/events", {
        eventHandlers: { userUpdate: handler },
      })
    );

    act(() => {
      mock.dispatch("userUpdate", { name: "Alice" });
    });

    expect(handler).toHaveBeenCalledWith({ name: "Alice" });
  });
});
```

---

## ✅ Summary

| Feature                  | Supported |
| ------------------------ | --------- |
| Default message handling | ✅         |
| Custom event types       | ✅         |
| Auto JSON parsing        | ✅         |
| Error handling + cleanup | ✅         |
| React hook reusability   | ✅         |

