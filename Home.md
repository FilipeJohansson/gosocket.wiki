# **GoSocket** Wiki

Welcome to the official Wiki for the **GoSocket** project! This documentation will guide you through getting started, understanding the core concepts, and building powerful WebSocket applications with Go.

---

## 1. Overview

### What is **GoSocket**?

**GoSocket** is a high-performance, scalable Go library for creating WebSocket servers. It's designed to simplify the handling of connections, messages, and client management, providing a fluent and robust API.

### Why use **GoSocket**?

* **Easy to Use**: A fluent API (`With...` methods) makes server configuration simple and readable.
* **Concurrent and Safe**: The library leverages goroutines and `sync.RWMutex` to ensure safe and efficient operations in concurrent environments.
* **Extensible**: Easily add custom middlewares, serializers, and event handlers for every step of the connection lifecycle (connect, message, disconnect).
* **Client Management**: It includes native support for managing clients, rooms, and broadcasting messages to specific groups or all clients.

---

## 2. Getting Started

### Installation

```sh
go get [github.com/FilipeJohansson/gosocket](https://github.com/FilipeJohansson/gosocket)
```

### Basic Example

Create a file named `main.go` and set up a simple WebSocket server.

```go
package main

import (
    "fmt"
    "net/http"

    "[github.com/FilipeJohansson/gosocket](https://github.com/FilipeJohansson/gosocket)"
)

func main() {
    // Create a new handler instance
    handler := gosocket.NewHandler()

    // Configure the event handlers
    handler.OnConnect(func(c *gosocket.Client, ctx *gosocket.HandlerContext) error {
        fmt.Printf("Client connected: %s\n", c.ID)
        return nil
    }).OnDisconnect(func(c *gosocket.Client, ctx *gosocket.HandlerContext) error {
        fmt.Printf("Client disconnected: %s\n", c.ID)
        return nil
    }).OnMessage(func(c *gosocket.Client, msg *gosocket.Message, ctx *gosocket.HandlerContext) error {
        fmt.Printf("Message received from %s: %s\n", c.ID, string(msg.RawData))
        
        // Send a response back to the client
        if err := c.Send([]byte("Message received!")); err != nil {
            return err
        }
        
        return nil
    })

    // Create the HTTP server
    server := &http.Server{
        Addr:    ":8080",
        Handler: handler,
    }

    fmt.Println("WebSocket server started on port 8080...")
    if err := server.ListenAndServe(); err != nil {
        fmt.Println("Error starting server:", err)
    }
}
```

---

## 3. Core Concepts

### `Handler`

The **Handler** is the core of your **GoSocket** server. It manages the business logic, configuration, and serves as the main route (`http.Handler`).

You can configure the `Handler` using its fluent API:

* `WithMaxConnections(max int)`: Sets the maximum number of connections.
* `WithMessageSize(size int64)`: Defines the maximum message size.
* `WithTimeout(read, write time.Duration)`: Configures read and write timeouts.
* `WithAllowedOrigins(origins []string)`: Specifies which origins are allowed to connect.
* `WithJSONSerializer()`: Enables support for JSON serialization/deserialization.

### Event `Handlers`

**GoSocket** uses an event-based system to manage the connection lifecycle. You define your callback functions using the `On...` methods:

* `OnConnect`: Called when a new client connects.
* `OnDisconnect`: Called when a client disconnects.
* `OnMessage`: A generic handler for any received message.
* `OnJSONMessage`: A specific handler for messages formatted as JSON.
* `OnError`: Called when an error occurs in the connection.

### `Client`

A **Client** represents a single WebSocket connection. It has methods to interact with the server and other clients:

* `Send(message []byte)`: Sends a raw byte message.
* `SendJSON(data interface{})`: Marshals and sends data as JSON.
* `JoinRoom(room string)`: Adds the client to a specific room.
* `LeaveRoom(room string)`: Removes the client from a room.
* `SetUserData(key string, value interface{})`: Stores arbitrary user data on the client, such as authentication information.

### `HandlerContext`

The HandlerContext provides useful information and functionality within your event handlers. It wraps a standard context.Context and includes connection details like:

* `RequestID()`: A unique ID for the request.
* `ClientIP()`: The client's IP address.
* `Header(key string)`: Access to HTTP headers from the request.
* `BroadcastToAll(message *Message)`: Sends a message to all connected clients.
* `BroadcastToRoom(room string, message *Message)`: Sends a message to all clients in a specific room.

---

## 4. Advanced Examples

### Authentication with `WithAuth`

You can use the `WithAuth` function to authenticate a request before establishing the WebSocket connection.

```go
authFunc := func(r *http.Request) (map[string]interface{}, error) {
    // Example: check for a token in the Authorization header
    token := r.Header.Get("Authorization")
    if token == "" {
        return nil, fmt.Errorf("missing authentication token")
    }

    // Your logic to validate the token and return user data
    userData := map[string]interface{}{
        "user_id":   "123",
        "username":  "testuser",
    }

    return userData, nil
}

handler := gosocket.NewHandler().WithAuth(authFunc)
```

### Room Management

Rooms are great for organizing clients into groups, allowing you to send messages to a subset of clients instead of everyone.

```go
// In the OnConnect handler, add the client to a room
handler.OnConnect(func(c *gosocket.Client, ctx *gosocket.HandlerContext) error {
    roomName := "general_chat"
    c.JoinRoom(roomName)
    
    // Broadcast a welcome message to the room
    ctx.BroadcastJSONToRoom(roomName, map[string]string{
        "event": "user_joined",
        "message": fmt.Sprintf("Welcome, %s!", c.ID),
    })

    return nil
})

// In an OnMessage handler, broadcast the message to the room
handler.OnJSONMessage(func(c *gosocket.Client, data interface{}, ctx *gosocket.HandlerContext) error {
    // Assuming the message has a room and content
    messageData, ok := data.(map[string]interface{})
    if !ok {
        return fmt.Errorf("invalid message format")
    }

    room, _ := messageData["room"].(string)
    content, _ := messageData["content"].(string)

    ctx.BroadcastJSONToRoom(room, map[string]string{
        "sender_id": c.ID,
        "content":   content,
    })

    return nil
})
```

---

## 5. Code Structure

### `Client`

Responsible for representing a single client connection. It contains the `websocket.Conn`, a message channel, and user-specific data.

### `Handler` and `HandlerContext`

The `Handler` manages the server's configuration, event handlers, and message processing logic. The `HandlerContext` provides the environment and tools for callback functions to operate within.

### `ServerConfig` and `HandlerConfig`

These configuration files allow you to customize the server and handler, including port, path, timeouts, and connection limits.
