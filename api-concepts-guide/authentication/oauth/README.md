# 🔐 OAuth 2.0 — Complete Guide

> **OAuth 2.0** is an authorization framework that enables third-party applications to obtain limited access to a user's account on an HTTP service without exposing the user's credentials.

---

## 📑 Table of Contents

- [Core Concepts](#core-concepts)
- [Roles](#roles)
- [Grant Types](#grant-types)
- [Authorization Code Flow](#authorization-code-flow)
- [PKCE Flow (SPA / Mobile)](#pkce-flow-spa--mobile)
- [Client Credentials Flow](#client-credentials-flow)
- [Token Lifecycle](#token-lifecycle)
- [Architecture Diagram](#architecture-diagram)
- [Data Models](#data-models)
- [Security Best Practices](#security-best-practices)

---

## Core Concepts

| Concept | Description |
|---------|-------------|
| **Authorization** | OAuth 2.0 handles *authorization*, not authentication (that's OpenID Connect) |
| **Delegated Access** | User grants app access to resources without sharing credentials |
| **Scopes** | Fine-grained permissions (`read:profile`, `write:posts`) |
| **Access Token** | Short-lived token used to access protected resources |
| **Refresh Token** | Long-lived token used to obtain new access tokens |
| **Authorization Code** | One-time code exchanged for tokens (never exposed to browser) |
| **PKCE** | Proof Key for Code Exchange — prevents code interception attacks |

---

## Roles

```mermaid
graph LR
    RO["👤 Resource Owner\n(User / Account Holder)"]
    C["📱 Client\n(Your App)"]
    AS["🏛️ Authorization Server\n(Google, GitHub, Auth0, Okta)"]
    RS["📦 Resource Server\n(API with protected data)"]

    RO -->|"Grants permission to"| C
    C -->|"Requests authorization from"| AS
    AS -->|"Issues tokens to"| C
    C -->|"Accesses resources using token"| RS
    RS -->|"Validates token with"| AS
```

---

## Grant Types

```mermaid
graph TD
    OAuth["OAuth 2.0\nGrant Types"]

    OAuth --> AC["🔑 Authorization Code\nBest for server-side web apps"]
    OAuth --> PKCE["🔒 Auth Code + PKCE\nBest for SPAs and mobile apps"]
    OAuth --> CC["🤖 Client Credentials\nBest for M2M / server-to-server"]
    OAuth --> ROG["⚠️ Resource Owner Password\nLegacy — avoid if possible"]
    OAuth --> Implicit["❌ Implicit Flow\nDeprecated — do not use"]

    AC --> AC1["✅ Most secure for web apps\n✅ Server keeps tokens private"]
    PKCE --> PKCE1["✅ No client secret needed\n✅ Prevents code interception"]
    CC --> CC1["✅ No user interaction needed\n✅ Fast for service-to-service"]
```

---

## Authorization Code Flow

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant C as 📱 Client App
    participant AS as 🏛️ Auth Server
    participant RS as 📦 Resource Server

    U->>C: Click "Login with Google"

    Note over C: Generate state = random string\n(CSRF protection)

    C->>U: Redirect to Auth Server\n?response_type=code\n&client_id=CLIENT_ID\n&redirect_uri=https://app.com/callback\n&scope=read:profile email\n&state=RANDOM_STATE

    U->>AS: User sees consent screen
    U->>AS: User grants permission ✅

    AS-->>C: Redirect to https://app.com/callback\n?code=AUTH_CODE\n&state=RANDOM_STATE

    Note over C: Verify state matches ✅

    C->>AS: POST /token\nclient_id, client_secret\ncode=AUTH_CODE\ngrant_type=authorization_code\nredirect_uri=https://app.com/callback

    AS-->>C: 200 OK\n{\n  "access_token": "eyJ...",\n  "token_type": "Bearer",\n  "expires_in": 3600,\n  "refresh_token": "def50...",\n  "scope": "read:profile email"\n}

    C->>RS: GET /api/profile\nAuthorization: Bearer eyJ...

    RS->>AS: Validate token
    AS-->>RS: Token valid ✅ { userId, scopes }

    RS-->>C: 200 OK { user profile data }
    C-->>U: User is logged in! 🎉
```

---

## PKCE Flow (SPA / Mobile)

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant C as 📱 SPA / Mobile App
    participant AS as 🏛️ Auth Server
    participant RS as 📦 Resource Server

    Note over C: Generate:\ncode_verifier = random 43-128 char string\ncode_challenge = BASE64URL(SHA256(code_verifier))

    C->>U: Redirect to Auth Server\n?response_type=code\n&code_challenge=ABC123\n&code_challenge_method=S256\n(NO client_secret!)

    U->>AS: Grant permission ✅
    AS-->>C: Redirect with ?code=AUTH_CODE

    C->>AS: POST /token\ncode=AUTH_CODE\ncode_verifier=ORIGINAL_VERIFIER\ngrant_type=authorization_code\n(NO client_secret!)

    Note over AS: Verify: SHA256(code_verifier) == code_challenge ✅

    AS-->>C: Access Token + Refresh Token
    C->>RS: API Call with Bearer Token
    RS-->>C: Protected Resource
```

> **Why PKCE?** SPAs and mobile apps can't store a `client_secret` securely. PKCE proves the token request comes from the same entity that initiated the flow, without needing a secret.

---

## Client Credentials Flow

```mermaid
sequenceDiagram
    participant SvcA as ⚙️ Service A
    participant AS as 🏛️ Auth Server
    participant SvcB as 📦 Service B (API)

    Note over SvcA: No user involved — machine to machine

    SvcA->>AS: POST /token\nclient_id=SERVICE_A_ID\nclient_secret=SERVICE_A_SECRET\ngrant_type=client_credentials\nscope=read:inventory write:orders

    AS-->>SvcA: 200 OK\n{\n  "access_token": "eyJ...",\n  "expires_in": 3600,\n  "token_type": "Bearer"\n}

    SvcA->>SvcB: POST /api/orders\nAuthorization: Bearer eyJ...

    SvcB->>AS: Introspect / validate token
    AS-->>SvcB: Valid ✅ { client_id, scopes }

    SvcB-->>SvcA: 201 Created { order }
```

---

## Token Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Requested : App initiates OAuth flow
    Requested --> Issued : User grants consent
    Issued --> Active : Token stored by client
    Active --> Expired : expires_in elapsed
    Expired --> Refreshed : Client sends refresh_token
    Refreshed --> Active : New access token issued
    Active --> Revoked : User revokes access\nor logout
    Expired --> Revoked : Refresh token expired\nor revoked
    Revoked --> [*]

    Active --> Valid : API validates token
    Valid --> Active : Token accepted ✅
```

### Token Refresh Flow

```mermaid
sequenceDiagram
    participant C as 📱 Client
    participant AS as 🏛️ Auth Server
    participant RS as 📦 Resource Server

    C->>RS: GET /api/data\nAuthorization: Bearer expired_token

    RS-->>C: 401 Unauthorized\n{ "error": "token_expired" }

    C->>AS: POST /token\ngrant_type=refresh_token\nrefresh_token=def50...\nclient_id=CLIENT_ID

    AS-->>C: 200 OK\n{\n  "access_token": "new_eyJ...",\n  "expires_in": 3600,\n  "refresh_token": "new_def50..."\n}

    C->>RS: GET /api/data\nAuthorization: Bearer new_eyJ...
    RS-->>C: 200 OK { data }
```

---

## Architecture Diagram

```mermaid
graph TB
    subgraph "Client Applications"
        Web["🌐 Web App\n(Auth Code + PKCE)"]
        Mobile["📱 Mobile App\n(Auth Code + PKCE)"]
        Service["⚙️ Backend Service\n(Client Credentials)"]
    end

    subgraph "Authorization Server"
        AuthEndpoint["🚪 /authorize\n(Login & Consent)"]
        TokenEndpoint["🎫 /token\n(Issue Tokens)"]
        IntrospectEndpoint["🔍 /introspect\n(Validate Tokens)"]
        JWKS["🔑 /.well-known/jwks.json\n(Public Keys)"]
        UserInfo["👤 /userinfo\n(OpenID Connect)"]
    end

    subgraph "Resource Servers"
        API1["📦 Users API"]
        API2["📦 Orders API"]
        API3["📦 Files API"]
    end

    subgraph "Token Storage"
        TokenDB["🗄️ Token DB\n(Refresh Tokens)"]
        SessionCache["⚡ Session Cache\n(Redis)"]
    end

    Web & Mobile -->|"Authorization Code + PKCE"| AuthEndpoint
    Service -->|"Client Credentials"| TokenEndpoint

    AuthEndpoint --> TokenEndpoint
    TokenEndpoint --> TokenDB & SessionCache
    TokenEndpoint -->|"Issues tokens"| Web & Mobile & Service

    Web & Mobile & Service -->|"Bearer Token"| API1 & API2 & API3
    API1 & API2 & API3 -->|"Validate"| IntrospectEndpoint
    API1 & API2 & API3 -->|"Verify JWT sig"| JWKS

    style AuthEndpoint fill:#4F46E5,color:#fff
    style TokenEndpoint fill:#4F46E5,color:#fff
```

---

## Data Models

```mermaid
erDiagram
    CLIENT {
        string client_id PK
        string client_secret_hash
        string name
        string[] redirect_uris
        string[] allowed_scopes
        string[] grant_types
        boolean is_confidential
    }

    AUTHORIZATION_CODE {
        string code PK
        string client_id FK
        string user_id FK
        string redirect_uri
        string[] scopes
        string code_challenge
        string challenge_method
        datetime expires_at
        boolean used
    }

    ACCESS_TOKEN {
        string jti PK
        string client_id FK
        string user_id FK
        string[] scopes
        datetime issued_at
        datetime expires_at
        boolean revoked
    }

    REFRESH_TOKEN {
        string token_hash PK
        string access_token_id FK
        string client_id FK
        string user_id FK
        datetime expires_at
        boolean revoked
    }

    USER_CONSENT {
        string id PK
        string user_id FK
        string client_id FK
        string[] granted_scopes
        datetime granted_at
    }

    CLIENT ||--o{ AUTHORIZATION_CODE : "issued for"
    CLIENT ||--o{ ACCESS_TOKEN : "issued for"
    CLIENT ||--o{ REFRESH_TOKEN : "issued for"
    CLIENT ||--o{ USER_CONSENT : "has"
    ACCESS_TOKEN ||--o| REFRESH_TOKEN : "paired with"
```

---

## Security Best Practices

| Category | Practice |
|----------|----------|
| **Tokens** | Use short-lived access tokens (5–60 min) |
| **Tokens** | Rotate refresh tokens on each use |
| **Tokens** | Store tokens in httpOnly, Secure cookies (not localStorage) |
| **PKCE** | Always use PKCE for public clients (SPAs, mobile) |
| **State** | Always validate `state` parameter to prevent CSRF |
| **Scopes** | Apply least-privilege — request only necessary scopes |
| **Redirect URIs** | Whitelist exact redirect URIs; no wildcards |
| **Secrets** | Never expose `client_secret` in frontend code |
| **TLS** | All OAuth endpoints must use HTTPS |
| **Revocation** | Implement token revocation endpoint (`/revoke`) |

---

← [gRPC](../../grpc/README.md) | [Back to Home](../../README.md) | [JWT →](../jwt/README.md)
