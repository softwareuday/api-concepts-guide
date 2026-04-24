# 🔌 WebSockets — Complete Guide

> **WebSockets** provide a persistent, full-duplex communication channel over a single TCP connection, enabling real-time data exchange between client and server.

---

## 📑 Table of Contents

- [Core Concepts](#core-concepts)
- [WebSocket vs HTTP](#websocket-vs-http)
- [Architecture Diagram](#architecture-diagram)
- [Handshake Flow](#handshake-flow)
- [Message Flow Diagrams](#message-flow-diagrams)
- [Data Model & Frame Structure](#data-model--frame-structure)
- [Real-World Patterns](#real-world-patterns)
- [Best Practices](#best-practices)

---

## Core Concepts

| Concept | Description |
|---------|-------------|
| **Full-Duplex** | Both client and server can send messages simultaneously |
| **Persistent Connection** | Single TCP connection stays open for the session |
| **Low Latency** | No HTTP overhead after initial handshake |
| **Event-Driven** | Push model — server pushes data without client polling |
| **Protocol Upgrade** | Starts as HTTP, upgrades to `ws://` or `wss://` |
| **Frames** | Data is sent in frames (text, binary, ping, pong, close) |

---

## WebSocket vs HTTP

```mermaid
graph TB
    subgraph "HTTP (Short Polling)"
        C1["Client"] -->|"GET /messages"| S1["Server"]
        S1 -->|"200 OK { data }"| C1
        C1 -->|"GET /messages (again, 1s later)"| S1
        S1 -->|"200 OK { no new data }"| C1
        C1 -->|"GET /messages (again, 1s later)"| S1
        S1 -->|"200 OK { new data! }"| C1
    end

    subgraph "WebSocket"
        C2["Client"] -->|"Upgrade: websocket"| S2["Server"]
        S2 -->|"101 Switching Protocols ✅"| C2
        S2 -->|"Push: new message!"| C2
        S2 -->|"Push: user joined!"| C2
        C2 -->|"Send: typing..."| S2
        S2 -->|"Push: new message!"| C2
    end
```

| Feature | HTTP Polling | WebSocket |
|---------|-------------|-----------|
| Connection | New per request | Persistent |
| Latency | High | Very Low |
| Server Push | ❌ No | ✅ Yes |
| Overhead | High (headers each time) | Minimal |
| Scalability | ✅ Easier | ⚠️ Stateful |
| Use Case | REST APIs | Chat, live data |

---

## Architecture Diagram

```mermaid
graph TB
    subgraph Clients
        Browser["🌐 Browser"]
        Mobile["📱 Mobile App"]
        IoT["🔧 IoT Device"]
    end

    subgraph Load Balancer
        LB["⚖️ Load Balancer\n(Sticky Sessions / IP Hash)"]
    end

    subgraph WebSocket Servers
        WS1["🔌 WS Server 1"]
        WS2["🔌 WS Server 2"]
        WS3["🔌 WS Server 3"]
    end

    subgraph Message Broker
        Broker["📨 Redis Pub/Sub\n(or Kafka / RabbitMQ)"]
    end

    subgraph Backend Services
        Auth["🔐 Auth Service"]
        MsgSvc["💬 Message Service"]
        NotifSvc["🔔 Notification Service"]
    end

    DB["🗄️ Database"]

    Browser & Mobile & IoT -->|"wss://api.example.com/ws"| LB
    LB --> WS1 & WS2 & WS3

    WS1 <-->|"Pub/Sub"| Broker
    WS2 <-->|"Pub/Sub"| Broker
    WS3 <-->|"Pub/Sub"| Broker

    WS1 & WS2 & WS3 --> Auth
    WS1 & WS2 & WS3 --> MsgSvc
    MsgSvc --> DB
    MsgSvc --> NotifSvc

    style Broker fill:#DC2626,color:#fff
```

> ⚠️ **Important**: With multiple WS servers, use a message broker (Redis Pub/Sub, Kafka) so a message sent to Server 1 can be pushed to clients connected to Server 2.

---

## Handshake Flow

```mermaid
sequenceDiagram
    participant C as 🖥️ Client
    participant S as 🔌 WebSocket Server

    Note over C,S: Phase 1 — HTTP Upgrade Handshake

    C->>S: GET /chat HTTP/1.1\nHost: server.example.com\nUpgrade: websocket\nConnection: Upgrade\nSec-WebSocket-Key: dGhlIHNhbXBsZQ==\nSec-WebSocket-Version: 13

    S-->>C: HTTP/1.1 101 Switching Protocols\nUpgrade: websocket\nConnection: Upgrade\nSec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=

    Note over C,S: ✅ Connection Established — Now Full-Duplex

    Note over C,S: Phase 2 — Bidirectional Messaging

    C->>S: Frame: TEXT { "type": "auth", "token": "..." }
    S-->>C: Frame: TEXT { "type": "auth_ok", "userId": "123" }

    C->>S: Frame: TEXT { "type": "message", "room": "general", "text": "Hello!" }
    S-->>C: Frame: TEXT { "type": "message", "from": "Alice", "text": "Hello!" }
    S-->>C: Frame: TEXT { "type": "message", "from": "Bob", "text": "Hi there!" }

    Note over C,S: Phase 3 — Keep-Alive

    S->>C: Frame: PING
    C-->>S: Frame: PONG

    Note over C,S: Phase 4 — Close Handshake

    C->>S: Frame: CLOSE (code: 1000 "Normal Closure")
    S-->>C: Frame: CLOSE
    Note over C,S: TCP Connection Closed
```

---

## Message Flow Diagrams

### Chat Room — Multi-Client Broadcast

```mermaid
sequenceDiagram
    participant Alice as 👩 Alice
    participant WSS as 🔌 WS Server
    participant Broker as 📨 Redis Pub/Sub
    participant Bob as 👨 Bob
    participant Charlie as 🧑 Charlie

    Alice->>WSS: JOIN room:general
    Bob->>WSS: JOIN room:general
    Charlie->>WSS: JOIN room:general

    WSS->>Broker: SUBSCRIBE room:general

    Alice->>WSS: MESSAGE "Hello everyone!"
    WSS->>Broker: PUBLISH room:general { from: Alice, msg: "Hello everyone!" }

    Broker-->>WSS: Event received
    WSS-->>Alice: Echo { from: Alice, msg: "Hello everyone!" }
    WSS-->>Bob: Push  { from: Alice, msg: "Hello everyone!" }
    WSS-->>Charlie: Push  { from: Alice, msg: "Hello everyone!" }
```

### Reconnection Strategy

```mermaid
flowchart TD
    Connect["🔌 Connect to wss://..."] --> Check{Connection\nSuccessful?}
    Check -->|Yes| Active["✅ Active Connection\n(Send/Receive messages)"]
    Check -->|No| Retry["⏳ Wait (Exponential Backoff)\n1s → 2s → 4s → 8s → 16s (max)"]
    Retry --> Attempt["🔄 Retry Connection"]
    Attempt --> Check

    Active --> Drop{Connection\nDropped?}
    Drop -->|Yes| Reconnect["🔁 Auto-Reconnect\n+ Replay missed messages"]
    Drop -->|No| Active

    Reconnect --> Check
```

---

## Data Model & Frame Structure

### WebSocket Frame Structure

```mermaid
graph LR
    subgraph WebSocket Frame
        FIN["FIN\n1 bit"]
        RSV["RSV1-3\n3 bits"]
        OP["Opcode\n4 bits"]
        MASK["MASK\n1 bit"]
        LEN["Payload Length\n7 / 7+16 / 7+64 bits"]
        MKEY["Masking Key\n0 or 32 bits"]
        DATA["Payload Data\nVariable"]
    end
```

### Opcode Types

| Opcode | Hex | Description |
|--------|-----|-------------|
| Continuation | 0x0 | Continuation frame |
| Text | 0x1 | UTF-8 text data |
| Binary | 0x2 | Binary data |
| Close | 0x8 | Close connection |
| Ping | 0x9 | Keep-alive ping |
| Pong | 0xA | Keep-alive pong |

### Message Protocol (Application Layer)

```json
// Client → Server: Send Chat Message
{
  "type": "chat.message",
  "room": "general",
  "text": "Hello World!",
  "timestamp": "2025-04-24T10:30:00Z"
}

// Server → Client: Broadcast
{
  "type": "chat.message",
  "room": "general",
  "text": "Hello World!",
  "from": {
    "id": "123",
    "name": "Alice"
  },
  "timestamp": "2025-04-24T10:30:00Z",
  "messageId": "msg_abc123"
}

// Server → Client: User Presence
{
  "type": "presence.update",
  "userId": "456",
  "status": "online"
}

// Client → Server: Typing Indicator
{
  "type": "chat.typing",
  "room": "general"
}
```

---

## Real-World Patterns

### Use Cases

```mermaid
mindmap
  root((WebSocket\nUse Cases))
    Chat Apps
      Direct Messages
      Group Rooms
      Typing Indicators
    Live Data
      Stock Prices
      Sports Scores
      IoT Telemetry
    Collaboration
      Google Docs Style
      Shared Whiteboards
      Code Editors
    Gaming
      Multiplayer State
      Real-Time Events
    Notifications
      Push Alerts
      Activity Feeds
```

---

## Best Practices

| Category | Practice |
|----------|----------|
| **Security** | Always use `wss://` (TLS) in production |
| **Security** | Authenticate on connection (send token in first message or header) |
| **Security** | Validate and sanitize all incoming messages |
| **Scalability** | Use sticky sessions or a message broker for multi-server setups |
| **Reliability** | Implement exponential backoff reconnection on client |
| **Reliability** | Send periodic pings to detect stale connections |
| **Performance** | Use binary frames for large payloads |
| **Performance** | Limit message size; reject oversized frames |
| **Design** | Define a clear message type protocol (`{ type, payload }`) |
| **Monitoring** | Track open connections, message rates, error rates |

---

← [GraphQL](../graphql/README.md) | [Back to Home](../README.md) | [gRPC →](../grpc/README.md)
