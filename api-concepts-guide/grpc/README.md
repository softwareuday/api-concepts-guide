# 📡 gRPC — Complete Guide

> **gRPC** (Google Remote Procedure Call) is a high-performance, open-source RPC framework that uses Protocol Buffers (Protobuf) as its interface definition language and HTTP/2 as its transport.

---

## 📑 Table of Contents

- [Core Concepts](#core-concepts)
- [gRPC vs REST](#grpc-vs-rest)
- [Architecture Diagram](#architecture-diagram)
- [Protocol Buffers (Protobuf)](#protocol-buffers-protobuf)
- [Service Types & Streaming](#service-types--streaming)
- [Request/Response Flow](#requestresponse-flow)
- [Data Model Diagram](#data-model-diagram)
- [Best Practices](#best-practices)

---

## Core Concepts

| Concept | Description |
|---------|-------------|
| **Protobuf** | Binary serialization format — compact and fast |
| **HTTP/2** | Multiplexed streams, header compression, binary framing |
| **Service Definition** | `.proto` files define services, methods, and message types |
| **Stub** | Auto-generated client code for calling remote methods |
| **Channel** | Long-lived connection to the gRPC server |
| **Interceptor** | Middleware for logging, auth, metrics (like HTTP middleware) |
| **Streaming** | 4 communication patterns (see below) |

---

## gRPC vs REST

| Feature | REST | gRPC |
|---------|------|------|
| Protocol | HTTP/1.1 | HTTP/2 |
| Format | JSON (text) | Protobuf (binary) |
| Contract | OpenAPI (optional) | `.proto` (required) |
| Code Gen | Optional | Native |
| Streaming | Limited | ✅ First-class |
| Browser Support | ✅ Native | ⚠️ Needs grpc-web proxy |
| Latency | Higher | Lower |
| Payload Size | Larger | ~3-10x smaller |
| Human Readable | ✅ Yes | ❌ Binary |
| Best For | Public APIs | Internal microservices |

---

## Architecture Diagram

```mermaid
graph TB
    subgraph Clients
        Go["🐹 Go Client\n(generated stub)"]
        Java["☕ Java Client\n(generated stub)"]
        Python["🐍 Python Client\n(generated stub)"]
    end

    subgraph gRPC Layer
        LB["⚖️ gRPC Load Balancer\n(Client-side or Envoy Proxy)"]
    end

    subgraph Microservices
        UserSvc["👤 User Service\n:50051"]
        OrderSvc["🛒 Order Service\n:50052"]
        InventorySvc["📦 Inventory Service\n:50053"]
        NotifSvc["🔔 Notification Service\n:50054"]
    end

    subgraph Shared
        Proto["📄 .proto Files\n(Shared Contract)"]
        ServiceMesh["🕸️ Service Mesh\n(Istio / Linkerd)"]
    end

    Go & Java & Python --> LB
    LB --> UserSvc & OrderSvc & InventorySvc

    OrderSvc -->|"gRPC Call"| InventorySvc
    OrderSvc -->|"gRPC Call"| NotifSvc
    UserSvc -->|"gRPC Call"| NotifSvc

    Proto -.->|"Generates stubs for"| Go & Java & Python
    Proto -.->|"Defines contracts for"| UserSvc & OrderSvc

    ServiceMesh -.-> UserSvc & OrderSvc & InventorySvc & NotifSvc

    style Proto fill:#F59E0B,color:#000
```

---

## Protocol Buffers (Protobuf)

### .proto File Example

```protobuf
syntax = "proto3";

package user.v1;
option go_package = "github.com/example/api/user/v1";

import "google/protobuf/timestamp.proto";

// ─── Enums ───────────────────────────────────────────

enum UserRole {
  USER_ROLE_UNSPECIFIED = 0;
  USER_ROLE_ADMIN       = 1;
  USER_ROLE_USER        = 2;
  USER_ROLE_MODERATOR   = 3;
}

// ─── Messages ────────────────────────────────────────

message User {
  string id         = 1;
  string name       = 2;
  string email      = 3;
  UserRole role     = 4;
  google.protobuf.Timestamp created_at = 5;
}

message GetUserRequest {
  string user_id = 1;
}

message GetUserResponse {
  User user = 1;
}

message ListUsersRequest {
  int32 page       = 1;
  int32 page_size  = 2;
}

message ListUsersResponse {
  repeated User users  = 1;
  int32 total_count    = 2;
}

message CreateUserRequest {
  string name      = 1;
  string email     = 2;
  string password  = 3;
  UserRole role    = 4;
}

message UserStreamEvent {
  enum EventType {
    CREATED = 0;
    UPDATED = 1;
    DELETED = 2;
  }
  EventType type  = 1;
  User user       = 2;
}

// ─── Service ─────────────────────────────────────────

service UserService {
  // Unary
  rpc GetUser(GetUserRequest) returns (GetUserResponse);
  rpc CreateUser(CreateUserRequest) returns (User);

  // Server Streaming
  rpc ListUsers(ListUsersRequest) returns (stream User);

  // Client Streaming
  rpc BulkCreateUsers(stream CreateUserRequest) returns (ListUsersResponse);

  // Bidirectional Streaming
  rpc WatchUsers(stream GetUserRequest) returns (stream UserStreamEvent);
}
```

### Protobuf Wire Format

```mermaid
graph LR
    subgraph "JSON (text)"
        JSON["{ \"id\": \"123\", \"name\": \"Alice\", \"email\": \"alice@example.com\" }\n≈ 60 bytes"]
    end

    subgraph "Protobuf (binary)"
        PB["0A 03 31 32 33 12 05 41 6C 69 63 65...\n≈ 20 bytes (~3x smaller)"]
    end

    JSON -->|"Encode"| PB
    PB -->|"Decode"| JSON
```

---

## Service Types & Streaming

```mermaid
sequenceDiagram
    participant C as 🖥️ Client
    participant S as 📡 gRPC Server

    Note over C,S: 1️⃣ Unary RPC (like REST)
    C->>S: GetUser(user_id: "123")
    S-->>C: User { id, name, email }

    Note over C,S: 2️⃣ Server Streaming
    C->>S: ListUsers(page_size: 100)
    S-->>C: stream User { id:1, ... }
    S-->>C: stream User { id:2, ... }
    S-->>C: stream User { id:3, ... }
    S-->>C: (stream closed)

    Note over C,S: 3️⃣ Client Streaming
    C->>S: stream CreateUserRequest { ... }
    C->>S: stream CreateUserRequest { ... }
    C->>S: stream CreateUserRequest { ... }
    C->>S: (stream closed)
    S-->>C: ListUsersResponse { total: 3 }

    Note over C,S: 4️⃣ Bidirectional Streaming
    C->>S: stream WatchRequest { id:1 }
    S-->>C: stream UserEvent { CREATED }
    C->>S: stream WatchRequest { id:2 }
    S-->>C: stream UserEvent { UPDATED }
    S-->>C: stream UserEvent { DELETED }
```

---

## Request/Response Flow

```mermaid
flowchart LR
    Client["🖥️ Client\n(Go / Python / Java)"]

    subgraph "gRPC Client Side"
        Stub["📦 Generated Stub\n(Type-safe method calls)"]
        CH["🔗 Channel\n(HTTP/2 connection)"]
        CInt["🔄 Client Interceptor\n(Auth, Logging, Retry)"]
    end

    subgraph "gRPC Server Side"
        SInt["🔄 Server Interceptor\n(Auth, Rate Limit, Tracing)"]
        Handler["⚙️ Handler\n(Your business logic)"]
        SStub["📦 Server Stub\n(Routing to handler)"]
    end

    DB["🗄️ Database"]

    Client --> Stub
    Stub --> CInt
    CInt --> CH
    CH -->|"HTTP/2 + Protobuf\nover TLS"| SInt
    SInt --> SStub
    SStub --> Handler
    Handler --> DB
    DB --> Handler
    Handler --> SStub
    SStub --> SInt
    SInt --> CH
    CH --> CInt
    CInt --> Stub
    Stub --> Client

    style CH fill:#4F46E5,color:#fff
```

---

## Data Model Diagram

```mermaid
erDiagram
    USER {
        string id PK
        string name
        string email
        UserRole role
        Timestamp createdAt
    }

    ORDER {
        string id PK
        string userId FK
        float totalAmount
        OrderStatus status
        Timestamp placedAt
    }

    ORDER_ITEM {
        string id PK
        string orderId FK
        string productId FK
        int quantity
        float unitPrice
    }

    PRODUCT {
        string id PK
        string name
        float price
        int stockCount
    }

    INVENTORY_EVENT {
        string id PK
        string productId FK
        int delta
        string reason
        Timestamp eventTime
    }

    USER ||--o{ ORDER : "places"
    ORDER ||--|{ ORDER_ITEM : "contains"
    PRODUCT ||--o{ ORDER_ITEM : "in"
    PRODUCT ||--o{ INVENTORY_EVENT : "tracks"
```

---

## Best Practices

| Category | Practice |
|----------|----------|
| **Design** | Follow proto3 conventions; always set field 0 = unspecified for enums |
| **Design** | Never reuse field numbers — they are the wire contract |
| **Design** | Use `google.protobuf.Timestamp` for all timestamps |
| **Security** | Enable TLS (use `credentials.NewTLS`) in production |
| **Security** | Use interceptors for auth token validation |
| **Performance** | Prefer server or bidirectional streaming for bulk data |
| **Performance** | Enable keepalives to detect dead connections |
| **Reliability** | Use deadlines/timeouts on every RPC call |
| **Reliability** | Implement retry with exponential backoff |
| **Observability** | Attach trace IDs via metadata; use OpenTelemetry |
| **Versioning** | Use package versioning (`user.v1`, `user.v2`); never break fields |

---

← [WebSockets](../websockets/README.md) | [Back to Home](../README.md) | [OAuth 2.0 →](../authentication/oauth/README.md)
