# 🔷 GraphQL — Complete Guide

> **GraphQL** is a query language for APIs and a runtime for executing those queries. It gives clients the power to ask for exactly what they need — nothing more, nothing less.

---

## 📑 Table of Contents

- [Core Concepts](#core-concepts)
- [GraphQL vs REST](#graphql-vs-rest)
- [Architecture Diagram](#architecture-diagram)
- [Schema & Type System](#schema--type-system)
- [Queries](#queries)
- [Mutations](#mutations)
- [Subscriptions](#subscriptions)
- [Resolver Flow](#resolver-flow)
- [Data Model Diagram](#data-model-diagram)
- [Request/Response Flow](#requestresponse-flow)
- [Best Practices](#best-practices)

---

## Core Concepts

| Concept | Description |
|---------|-------------|
| **Schema** | The contract between client and server; defines all types and operations |
| **Query** | Read-only fetch operation |
| **Mutation** | Write operation (create, update, delete) |
| **Subscription** | Real-time event-based data stream |
| **Resolver** | Function that resolves each field in the schema |
| **Type System** | Strongly typed — every field has a defined type |
| **Introspection** | Clients can query the schema itself |

---

## GraphQL vs REST

```mermaid
graph LR
    subgraph REST - Multiple Endpoints
        R1["GET /users/1"]
        R2["GET /users/1/posts"]
        R3["GET /users/1/followers"]
    end

    subgraph GraphQL - Single Endpoint
        GQL["POST /graphql\n\nquery {\n  user(id: 1) {\n    name\n    posts { title }\n    followers { name }\n  }\n}"]
    end

    REST -->|"3 round trips\nOver-fetching likely"| Slow["🐢 Slow"]
    GraphQL -->|"1 round trip\nExact data only"| Fast["🚀 Efficient"]
```

**Over-fetching & Under-fetching:**

```
REST Problem:
  GET /users/1  →  returns 20 fields, client only needs 3  ← Over-fetching
  GET /users/1  →  no posts included, needs another call   ← Under-fetching

GraphQL Solution:
  Ask for exactly { id, name, posts { title } } — done in one request ✅
```

---

## Architecture Diagram

```mermaid
graph TB
    subgraph Clients
        Web["🌐 Web App"]
        Mobile["📱 Mobile App"]
        Native["🖥️ Desktop App"]
    end

    GW["🚪 GraphQL Gateway\n(Apollo / Hasura / GraphQL Yoga)"]

    subgraph Resolvers
        UserR["👤 User Resolver"]
        PostR["📝 Post Resolver"]
        CommentR["💬 Comment Resolver"]
        ProductR["📦 Product Resolver"]
    end

    subgraph Data Sources
        PSQL["🗄️ PostgreSQL"]
        Mongo["🍃 MongoDB"]
        Redis["⚡ Redis"]
        ExtAPI["🌐 External REST API"]
    end

    Web & Mobile & Native -->|"POST /graphql\n{ query, variables }"| GW

    GW --> UserR & PostR & CommentR & ProductR

    UserR --> PSQL
    PostR --> PSQL & Mongo
    CommentR --> Mongo & Redis
    ProductR --> ExtAPI & Redis
```

---

## Schema & Type System

```graphql
# Scalar Types
scalar Date
scalar JSON

# Enum
enum Role {
  ADMIN
  USER
  MODERATOR
}

enum PostStatus {
  DRAFT
  PUBLISHED
  ARCHIVED
}

# Object Types
type User {
  id: ID!
  name: String!
  email: String!
  role: Role!
  posts(limit: Int = 10): [Post!]!
  followers: [User!]!
  createdAt: Date!
}

type Post {
  id: ID!
  title: String!
  content: String!
  status: PostStatus!
  author: User!
  comments: [Comment!]!
  tags: [String!]!
  createdAt: Date!
}

type Comment {
  id: ID!
  body: String!
  author: User!
  post: Post!
  createdAt: Date!
}

# Input Types (for mutations)
input CreateUserInput {
  name: String!
  email: String!
  password: String!
  role: Role = USER
}

input CreatePostInput {
  title: String!
  content: String!
  tags: [String!]
}

# Pagination
type PaginatedPosts {
  data: [Post!]!
  totalCount: Int!
  hasNextPage: Boolean!
  cursor: String
}

# Root Types
type Query {
  user(id: ID!): User
  users(limit: Int, offset: Int): [User!]!
  post(id: ID!): Post
  posts(limit: Int, cursor: String): PaginatedPosts!
  me: User
}

type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, name: String, email: String): User!
  deleteUser(id: ID!): Boolean!
  createPost(input: CreatePostInput!): Post!
  publishPost(id: ID!): Post!
}

type Subscription {
  postCreated: Post!
  commentAdded(postId: ID!): Comment!
  userJoined: User!
}
```

---

## Queries

```mermaid
sequenceDiagram
    participant C as 🖥️ Client
    participant GQL as 🔷 GraphQL Server
    participant R as 🔄 Resolvers
    participant DB as 🗄️ Database

    C->>GQL: POST /graphql\n{ query, variables }
    GQL->>GQL: Parse & Validate\nagainst Schema
    GQL->>R: Execute Query Tree
    R->>DB: Fetch User
    DB-->>R: User Data
    R->>DB: Fetch User's Posts
    DB-->>R: Posts Data
    R-->>GQL: Resolved Data Tree
    GQL-->>C: { "data": { "user": {...} } }
```

**Query Example:**
```graphql
# Fetch user with posts and followers
query GetUserProfile($userId: ID!) {
  user(id: $userId) {
    id
    name
    email
    role
    posts(limit: 5) {
      id
      title
      status
      createdAt
    }
    followers {
      id
      name
    }
  }
}

# Variables
{
  "userId": "123"
}
```

---

## Mutations

```graphql
# Create a new user
mutation CreateUser {
  createUser(input: {
    name: "Alice Johnson"
    email: "alice@example.com"
    password: "securepassword123"
    role: ADMIN
  }) {
    id
    name
    email
    createdAt
  }
}

# Response
{
  "data": {
    "createUser": {
      "id": "456",
      "name": "Alice Johnson",
      "email": "alice@example.com",
      "createdAt": "2025-04-24T10:30:00Z"
    }
  }
}
```

---

## Subscriptions

```mermaid
sequenceDiagram
    participant C as 🖥️ Client
    participant GQL as 🔷 GraphQL Server
    participant PubSub as 📨 PubSub Engine
    participant DB as 🗄️ Database

    C->>GQL: WebSocket Upgrade\n(subscription { commentAdded(postId:"1") { ... } })
    GQL-->>C: Connection Established ✅

    Note over C,GQL: Connection stays open...

    GQL->>PubSub: Subscribe to COMMENT_ADDED:1

    Note over DB: New comment is created

    DB->>PubSub: Publish COMMENT_ADDED event
    PubSub->>GQL: New comment payload
    GQL-->>C: Push { "data": { "commentAdded": {...} } }
    GQL-->>C: Push { "data": { "commentAdded": {...} } }
```

---

## Resolver Flow

```mermaid
graph TD
    Q["📥 Incoming Query\nquery { user(id:1) { name posts { title } } }"]

    Q --> R1["Resolve user(id:1)\n→ DB: SELECT * FROM users WHERE id=1"]
    R1 --> U["User Object\n{ id:1, name:'Alice', ... }"]

    U --> R2["Resolve user.name\n→ 'Alice' (scalar, done)"]
    U --> R3["Resolve user.posts\n→ DB: SELECT * FROM posts WHERE user_id=1"]

    R3 --> P1["Post { id:10, title:'Hello' }"]
    R3 --> P2["Post { id:11, title:'World' }"]

    P1 --> R4["Resolve post.title\n→ 'Hello' (scalar, done)"]
    P2 --> R5["Resolve post.title\n→ 'World' (scalar, done)"]

    style Q fill:#6366F1,color:#fff
    style U fill:#059669,color:#fff
```

---

## Data Model Diagram

```mermaid
erDiagram
    USER {
        ID id PK
        string name
        string email
        string passwordHash
        Role role
        datetime createdAt
    }

    POST {
        ID id PK
        string title
        string content
        PostStatus status
        ID authorId FK
        datetime createdAt
    }

    COMMENT {
        ID id PK
        string body
        ID authorId FK
        ID postId FK
        datetime createdAt
    }

    TAG {
        ID id PK
        string name
    }

    POST_TAG {
        ID postId FK
        ID tagId FK
    }

    FOLLOW {
        ID followerId FK
        ID followingId FK
    }

    USER ||--o{ POST : "writes"
    USER ||--o{ COMMENT : "writes"
    POST ||--o{ COMMENT : "has"
    POST ||--o{ POST_TAG : "tagged with"
    TAG ||--o{ POST_TAG : "applied to"
    USER ||--o{ FOLLOW : "follows"
```

---

## Request/Response Flow

```mermaid
flowchart LR
    Client -->|"POST /graphql\nContent-Type: application/json\n\n{ query, variables, operationName }"| Server

    Server --> Parse["1️⃣ Parse\nAST Generation"]
    Parse --> Validate["2️⃣ Validate\nCheck against Schema"]
    Validate --> Execute["3️⃣ Execute\nRun Resolvers"]
    Execute --> Format["4️⃣ Format\nBuild Response"]

    Format -->|"200 OK\n{ data: {...} }"| Client
    Validate -->|"200 OK\n{ errors: [...] }"| Client
```

---

## Best Practices

| Category | Practice |
|----------|----------|
| **Performance** | Use DataLoader to batch and cache DB calls (N+1 problem) |
| **Performance** | Implement query complexity limits |
| **Performance** | Use persisted queries in production |
| **Security** | Disable introspection in production |
| **Security** | Implement field-level authorization in resolvers |
| **Security** | Limit query depth to prevent DoS |
| **Schema** | Use `!` (non-null) deliberately |
| **Schema** | Use `input` types for mutations, not raw scalars |
| **Schema** | Version via schema evolution, not URL versioning |
| **Errors** | Never expose internal errors to client |

---

← [REST APIs](../rest-api/README.md) | [Back to Home](../README.md) | [WebSockets →](../websockets/README.md)
