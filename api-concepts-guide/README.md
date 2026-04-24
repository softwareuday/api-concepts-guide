# 🌐 API Concepts — Complete Guide

> A comprehensive reference for modern API design, protocols, and authentication patterns. Includes architecture diagrams, flow maps, and detailed explanations for every major concept.

---

## 📚 Table of Contents

| Topic | Description |
|-------|-------------|
| [REST APIs](./rest-api/README.md) | HTTP methods, status codes, resource design, request/response flows |
| [GraphQL](./graphql/README.md) | Queries, mutations, subscriptions, schema design, resolver architecture |
| [WebSockets](./websockets/README.md) | Full-duplex communication, handshake, real-time patterns |
| [gRPC](./grpc/README.md) | Protocol Buffers, service definitions, streaming, HTTP/2 |
| [OAuth 2.0](./authentication/oauth/README.md) | Authorization flows, grant types, token lifecycle |
| [JWT](./authentication/jwt/README.md) | Token structure, signing, verification, best practices |

---

## 🗺️ High-Level API Landscape

```mermaid
mindmap
  root((APIs))
    REST
      HTTP Methods
      Status Codes
      CRUD
      JSON
    GraphQL
      Query
      Mutation
      Subscription
      Schema
    WebSockets
      Full-Duplex
      Real-Time
      Events
    gRPC
      Protobuf
      HTTP/2
      Streaming
    Auth
      OAuth 2.0
        Auth Code
        Client Credentials
        PKCE
      JWT
        Header
        Payload
        Signature
```

---

## ⚡ Quick Comparison

| Feature | REST | GraphQL | WebSockets | gRPC |
|---------|------|---------|------------|------|
| Protocol | HTTP/1.1+ | HTTP | WS / WSS | HTTP/2 |
| Data Format | JSON / XML | JSON | Any | Protobuf |
| Communication | Request/Response | Request/Response | Bi-directional | Bi-directional |
| Caching | ✅ Easy | ⚠️ Complex | ❌ No | ❌ No |
| Real-Time | ❌ Polling | ✅ Subscriptions | ✅ Native | ✅ Streaming |
| Type Safety | ❌ No | ✅ Schema | ❌ No | ✅ Protobuf |
| Learning Curve | Low | Medium | Medium | High |
| Browser Support | ✅ Native | ✅ Native | ✅ Native | ⚠️ Needs proxy |

---

## 🏗️ Overall Architecture Map

```mermaid
graph TD
    Client["🖥️ Client\n(Browser / Mobile / Server)"]

    Client -->|HTTP Request| REST["⚙️ REST API"]
    Client -->|HTTP POST| GQL["🔷 GraphQL"]
    Client -->|WS Handshake| WS["🔌 WebSocket"]
    Client -->|HTTP/2| GRPC["📡 gRPC"]

    REST --> Auth["🔐 Auth Layer\n(OAuth 2.0 / JWT)"]
    GQL --> Auth
    WS --> Auth
    GRPC --> Auth

    Auth --> BL["📦 Business Logic"]
    BL --> DB["🗄️ Database"]
    BL --> Cache["⚡ Cache\n(Redis / Memcached)"]
    BL --> MQ["📨 Message Queue"]

    style Client fill:#4F46E5,color:#fff
    style Auth fill:#DC2626,color:#fff
    style BL fill:#059669,color:#fff
```

---

## 🚀 Getting Started

Clone this repo and navigate to any topic:

```bash
git clone https://github.com/your-username/api-concepts-guide.git
cd api-concepts-guide
```

Each folder contains:
- 📖 Full concept explanation
- 🗺️ Architecture diagrams (Mermaid)
- 🔄 Request/Response flow diagrams
- 🔐 Auth flow diagrams (where applicable)
- 📐 Data model diagrams
- 💡 Code examples
- ✅ Best practices

---

## 🤝 Contributing

Pull requests are welcome! Please open an issue first to discuss major changes.

---

## 📄 License

MIT © [Your Name]
