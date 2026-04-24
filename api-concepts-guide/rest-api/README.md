# ⚙️ REST APIs — Complete Guide

> **REST** (Representational State Transfer) is an architectural style for building networked applications using stateless HTTP requests to perform CRUD operations on resources.

---

## 📑 Table of Contents

- [Core Concepts](#core-concepts)
- [HTTP Methods](#http-methods)
- [Status Codes](#status-codes)
- [Request/Response Flow](#requestresponse-flow)
- [Architecture Diagram](#architecture-diagram)
- [Resource Design & Data Models](#resource-design--data-models)
- [REST Constraints](#rest-constraints)
- [Versioning Strategies](#versioning-strategies)
- [Best Practices](#best-practices)

---

## Core Concepts

REST is built on **6 guiding constraints**:

1. **Client-Server** — Separation of concerns between UI and data storage
2. **Stateless** — Each request contains all information needed; no session on server
3. **Cacheable** — Responses must define themselves as cacheable or non-cacheable
4. **Uniform Interface** — Consistent resource identification via URIs
5. **Layered System** — Client doesn't know if connected to end server or intermediary
6. **Code on Demand** *(optional)* — Server can send executable code to client

---

## HTTP Methods

| Method | CRUD | Safe | Idempotent | Description |
|--------|------|------|------------|-------------|
| `GET` | Read | ✅ | ✅ | Retrieve a resource |
| `POST` | Create | ❌ | ❌ | Create a new resource |
| `PUT` | Update | ❌ | ✅ | Replace entire resource |
| `PATCH` | Update | ❌ | ❌ | Partially update resource |
| `DELETE` | Delete | ❌ | ✅ | Remove a resource |
| `HEAD` | Read | ✅ | ✅ | Like GET but no body |
| `OPTIONS` | — | ✅ | ✅ | Describe communication options |

---

## Status Codes

```mermaid
graph LR
    A[HTTP Status Codes] --> B["1xx\nInformational"]
    A --> C["2xx\nSuccess"]
    A --> D["3xx\nRedirection"]
    A --> E["4xx\nClient Error"]
    A --> F["5xx\nServer Error"]

    C --> C1["200 OK"]
    C --> C2["201 Created"]
    C --> C3["204 No Content"]

    D --> D1["301 Moved Permanently"]
    D --> D2["304 Not Modified"]

    E --> E1["400 Bad Request"]
    E --> E2["401 Unauthorized"]
    E --> E3["403 Forbidden"]
    E --> E4["404 Not Found"]
    E --> E5["422 Unprocessable Entity"]
    E --> E6["429 Too Many Requests"]

    F --> F1["500 Internal Server Error"]
    F --> F2["502 Bad Gateway"]
    F --> F3["503 Service Unavailable"]
```

---

## Request/Response Flow

```mermaid
sequenceDiagram
    participant C as 🖥️ Client
    participant LB as ⚖️ Load Balancer
    participant GW as 🚪 API Gateway
    participant Auth as 🔐 Auth Service
    participant API as ⚙️ REST API
    participant DB as 🗄️ Database
    participant Cache as ⚡ Cache

    C->>LB: HTTP Request (GET /api/v1/users/123)
    LB->>GW: Forward Request
    GW->>Auth: Validate Token (JWT/OAuth)
    Auth-->>GW: Token Valid ✅

    GW->>API: Authorized Request + User Context
    API->>Cache: Check Cache (key: user:123)
    
    alt Cache Hit
        Cache-->>API: Return Cached Data
    else Cache Miss
        API->>DB: SELECT * FROM users WHERE id=123
        DB-->>API: User Record
        API->>Cache: Store in Cache (TTL: 300s)
    end

    API-->>GW: 200 OK + JSON Response
    GW-->>LB: Response
    LB-->>C: 200 OK\n{"id":123,"name":"Alice",...}
```

---

## Architecture Diagram

```mermaid
graph TB
    subgraph Clients
        Web["🌐 Web App"]
        Mobile["📱 Mobile App"]
        ThirdParty["🔗 3rd Party"]
    end

    subgraph Gateway Layer
        LB["⚖️ Load Balancer"]
        GW["🚪 API Gateway\n(Rate Limiting, Logging, Auth)"]
    end

    subgraph Services
        UserAPI["👤 Users API\n/api/v1/users"]
        ProductAPI["📦 Products API\n/api/v1/products"]
        OrderAPI["🛒 Orders API\n/api/v1/orders"]
    end

    subgraph Data Layer
        UserDB["🗄️ Users DB\n(PostgreSQL)"]
        ProductDB["🗄️ Products DB\n(MongoDB)"]
        OrderDB["🗄️ Orders DB\n(PostgreSQL)"]
        Redis["⚡ Redis Cache"]
    end

    Web & Mobile & ThirdParty --> LB
    LB --> GW
    GW --> UserAPI & ProductAPI & OrderAPI
    UserAPI --> UserDB & Redis
    ProductAPI --> ProductDB & Redis
    OrderAPI --> OrderDB & Redis
```

---

## Resource Design & Data Models

### URI Design Principles

```
✅ Good                          ❌ Bad
────────────────────────────────────────────────
GET  /users                      GET /getUsers
GET  /users/123                  GET /user?id=123
POST /users                      POST /createUser
PUT  /users/123                  PUT /updateUser/123
DELETE /users/123                DELETE /deleteUser?id=123
GET  /users/123/orders           GET /getUserOrders?userId=123
GET  /users/123/orders/456       GET /getOrderForUser?uId=123&oId=456
```

### Data Model Diagram

```mermaid
erDiagram
    USER {
        int id PK
        string name
        string email
        string role
        datetime created_at
        datetime updated_at
    }

    PRODUCT {
        int id PK
        string name
        float price
        int stock
        int category_id FK
        datetime created_at
    }

    ORDER {
        int id PK
        int user_id FK
        float total_amount
        string status
        datetime placed_at
    }

    ORDER_ITEM {
        int id PK
        int order_id FK
        int product_id FK
        int quantity
        float unit_price
    }

    CATEGORY {
        int id PK
        string name
        int parent_id FK
    }

    USER ||--o{ ORDER : "places"
    ORDER ||--|{ ORDER_ITEM : "contains"
    PRODUCT ||--o{ ORDER_ITEM : "included in"
    CATEGORY ||--o{ PRODUCT : "classifies"
    CATEGORY ||--o{ CATEGORY : "has subcategory"
```

### JSON Request/Response Examples

**POST /api/v1/users — Create User**
```json
// Request Body
{
  "name": "Alice Johnson",
  "email": "alice@example.com",
  "role": "admin"
}

// Response: 201 Created
{
  "id": 123,
  "name": "Alice Johnson",
  "email": "alice@example.com",
  "role": "admin",
  "created_at": "2025-04-24T10:30:00Z"
}
```

**GET /api/v1/users?page=1&limit=10 — List Users**
```json
// Response: 200 OK
{
  "data": [
    { "id": 1, "name": "Alice", "email": "alice@example.com" },
    { "id": 2, "name": "Bob",   "email": "bob@example.com" }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 150,
    "pages": 15
  }
}
```

---

## REST Constraints

```mermaid
graph LR
    subgraph REST Constraints
        CS["🔀 Client-Server\nSeparation of concerns"]
        SL["📦 Stateless\nNo server-side sessions"]
        CA["⚡ Cacheable\nResponses define cacheability"]
        UI["🔗 Uniform Interface\nConsistent URIs"]
        LS["🏗️ Layered System\nTransparent intermediaries"]
        CD["💻 Code on Demand\n(Optional)"]
    end
```

---

## Versioning Strategies

```mermaid
graph TD
    V[API Versioning] --> URI["URI Path\nhttps://api.example.com/v1/users"]
    V --> Header["Custom Header\nX-API-Version: 1"]
    V --> Accept["Accept Header\nAccept: application/vnd.api+json;version=1"]
    V --> QP["Query Param\nhttps://api.example.com/users?version=1"]

    URI -->|"✅ Most common\n✅ Easy to test\n⚠️ Pollutes URI"| U1[" "]
    Header -->|"✅ Clean URI\n⚠️ Less discoverable"| H1[" "]
```

---

## Best Practices

| Category | Practice |
|----------|----------|
| **Naming** | Use nouns, not verbs (`/users` not `/getUsers`) |
| **Naming** | Use plural nouns for collections (`/users` not `/user`) |
| **Naming** | Use kebab-case for multi-word paths (`/user-profiles`) |
| **Security** | Always use HTTPS |
| **Security** | Validate and sanitize all inputs |
| **Security** | Implement rate limiting |
| **Performance** | Use pagination for large collections |
| **Performance** | Implement caching with ETags |
| **Performance** | Support field filtering (`?fields=id,name`) |
| **Errors** | Return meaningful error messages with codes |
| **Errors** | Use proper HTTP status codes |
| **Versioning** | Version your API from day one |
| **Docs** | Use OpenAPI / Swagger spec |

---

← [Back to Home](../README.md) | [GraphQL →](../graphql/README.md)
