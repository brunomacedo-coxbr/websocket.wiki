The WebSocket Client provides a robust and efficient way to establish a WebSocket connection, handle authentication, and process messages. It ensures reliable communication between the server and the client, with automatic reconnection capabilities.

### Features
- **Bidirectional Communication**: Enables real-time, low-latency communication between the server and the client.
- **Reliable Authentication**: Handles authentication seamlessly, ensuring secure connections.
- **Automatic Reconnection**: Attempts to reconnect automatically if the connection is lost, up to a specified number of attempts.
- **Message Handling**: Processes different types of messages, including authentication responses and data messages.

### Installation
To install the WebSocket Client, use the following command:
```bash
yarn add ws-cox-client
```

### Usage
Here's an example of how to use the WebSocket Client:

```typescript
import WebSocketClient, { IMessageData } from "ws-cox-client";

const handleMessage = (data: IMessageData) => {
  console.log("Received message:", data.message);
};

const wsClient = WebSocketClient(
  "wss://example.com/socket",
  "your-auth-token",
  handleMessage
);

// Send a message
wsClient.sendMessage(JSON.stringify({ message: "Hello", id: "1" }));

// Disconnect the WebSocket
wsClient.disconnect();
```

### API Reference

#### `WebSocketClient(url: string, token: string, onMessage: (data: IMessageData) => void): WSClient`
Creates a WebSocket client that connects to the specified URL, handles authentication, and processes messages.

- **Parameters**:
  - `url` (string): The URL to connect to.
  - `token` (string): The authentication token.
  - `onMessage` (function): A callback function that is invoked when a message of type `IMessageData` is received.

- **Returns**: An object with methods to send messages and disconnect the WebSocket.

#### `WSClient.sendMessage(message: string): void`
Sends a message over the WebSocket connection.

- **Parameters**:
  - `message` (string): The message to send.

#### `WSClient.disconnect(): void`
Closes the WebSocket connection.

### Types

#### `interface AuthMessage`
Represents a message used for authentication.

- **Properties**:
  - `type` (string): The type of the message, always `"auth"`.
  - `token` (string): The authentication token.

#### `interface AuthResponse`
Represents a response to an authentication message.

- **Properties**:
  - `type` (string): The type of the message, always `"auth"`.
  - `success` (boolean): Indicates whether the authentication was successful.

#### `interface IMessageData`
Represents data received from the WebSocket.

- **Properties**:
  - `message` (string): The message content.
  - `id` (string): The unique identifier of the message.

#### `type Message`
Represents the different types of messages that can be received or sent.

- **Types**:
  - `AuthMessage`
  - `AuthResponse`
  - `IMessageData`

### Utility Functions

#### `isAuthResponse(message: Message): message is AuthResponse`
Type guard to determine if a message is of type `AuthResponse`.

- **Parameters**:
  - `message` (Message): The message to check.

- **Returns**: `true` if the message is an `AuthResponse`, `false` otherwise.

### Error Handling
The WebSocket Client includes error handling for various scenarios, such as failed authentication and unexpected message formats. It logs errors to the console and attempts to reconnect if the connection is lost.
