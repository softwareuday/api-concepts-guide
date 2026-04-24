# 🎫 JWT (JSON Web Tokens) — Complete Guide

> **JWT** (JSON Web Token) is a compact, self-contained, URL-safe token format for securely transmitting information between parties as a JSON object, cryptographically signed for verification.

---

## 📑 Table of Contents

- [Core Concepts](#core-concepts)
- [JWT Structure](#jwt-structure)
- [Signing Algorithms](#signing-algorithms)
- [Creation & Verification Flow](#creation--verification-flow)
- [JWT in Auth Architecture](#jwt-in-auth-architecture)
- [Access Token + Refresh Token Pattern](#access-token--refresh-token-pattern)
- [Data Model](#data-model)
- [JWT vs Session Tokens](#jwt-vs-session-tokens)
- [Best Practices & Common Pitfalls](#best-practices--common-pitfalls)

---

## Core Concepts

| Concept | Description |
|---------|-------------|
| **Self-contained** | Token carries all necessary info — no DB lookup needed to verify |
| **Signed** | Header + Payload are signed, so tampering is detectable |
| **NOT encrypted by default** | Payload is Base64URL encoded, not encrypted — don't store secrets |
| **Stateless** | Server doesn't store token — enables horizontal scaling |
| **Claims** | Key-value pairs inside the payload (registered, public, private) |

---

## JWT Structure

A JWT is three Base64URL-encoded parts separated by dots:

```
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9    ← Header
.
eyJzdWIiOiIxMjMiLCJuYW1lIjoiQWxpY2UiLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE3MTQwMDAwMDAsImV4cCI6MTcxNDAwMzYwMH0=
                                           ← Payload
.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
                                           ← Signature
```

```mermaid
graph LR
    subgraph "JWT Token"
        H["🔵 HEADER\n(Base64URL)"]
        DOT1["."]
        P["🟢 PAYLOAD\n(Base64URL)"]
        DOT2["."]
        S["🔴 SIGNATURE\n(Base64URL)"]
    end

    H --- DOT1 --- P --- DOT2 --- S

    H -->|"Decodes to"| HD["{
  \"alg\": \"RS256\",
  \"typ\": \"JWT\"
}"]

    P -->|"Decodes to"| PD["{
  \"sub\": \"user_123\",
  \"name\": \"Alice\",
  \"role\": \"admin\",
  \"iat\": 1714000000,
  \"exp\": 1714003600
}"]

    S -->|"Computed as"| SD["RSASHA256(\n  base64url(header) + '.' + base64url(payload),\n  privateKey\n)"]
```

### Header

```json
{
  "alg": "RS256",   // Algorithm used to sign
  "typ": "JWT",     // Token type
  "kid": "key-001" // Key ID (for key rotation)
}
```

### Payload — Standard Claims (RFC 7519)

```json
{
  "iss": "https://auth.example.com",   // Issuer
  "sub": "user_123",                   // Subject (user ID)
  "aud": "https://api.example.com",    // Audience
  "exp": 1714003600,                   // Expiration (Unix timestamp)
  "nbf": 1714000000,                   // Not Before
  "iat": 1714000000,                   // Issued At
  "jti": "unique-token-id-abc123",     // JWT ID (prevent replay)

  // Custom claims
  "name": "Alice Johnson",
  "email": "alice@example.com",
  "role": "admin",
  "permissions": ["read:users", "write:users", "delete:users"]
}
```

---

## Signing Algorithms

```mermaid
graph TD
    Alg["JWT Signing Algorithms"]

    Alg --> Sym["🔑 Symmetric\n(Same key for sign + verify)"]
    Alg --> Asym["🗝️ Asymmetric\n(Private key signs, Public key verifies)"]

    Sym --> HS256["HS256\nHMAC-SHA256"]
    Sym --> HS384["HS384\nHMAC-SHA384"]
    Sym --> HS512["HS512\nHMAC-SHA512"]

    Asym --> RS256["RS256\nRSA-SHA256\n(Most common)"]
    Asym --> RS384["RS384\nRSA-SHA384"]
    Asym --> ES256["ES256\nECDSA P-256\n(Smaller, faster)"]
    Asym --> PS256["PS256\nRSA-PSS SHA256"]

    RS256 -->|"✅ Best for"| U1["Public APIs\nMultiple services verifying\nKey rotation via JWKS"]
    HS256 -->|"✅ Best for"| U2["Single-service apps\nSimple setups"]
    ES256 -->|"✅ Best for"| U3["Mobile / IoT\nSmall token size important"]
```

---

## Creation & Verification Flow

### Token Creation (Login)

```mermaid
sequenceDiagram
    participant C as 🖥️ Client
    participant AS as 🏛️ Auth Server
    participant DB as 🗄️ User DB

    C->>AS: POST /auth/login\n{ email, password }

    AS->>DB: SELECT user WHERE email = ?
    DB-->>AS: User record

    AS->>AS: bcrypt.compare(password, hash)
    Note over AS: Password valid ✅

    AS->>AS: Build payload:\n{ sub, name, role, iat, exp, jti }

    AS->>AS: Sign with RS256\nusing private key 🔑

    AS-->>C: 200 OK\n{\n  "access_token": "eyJ...",\n  "refresh_token": "def50...",\n  "expires_in": 3600\n}
```

### Token Verification (API Request)

```mermaid
sequenceDiagram
    participant C as 🖥️ Client
    participant API as 📦 Resource Server
    participant JWKS as 🔑 JWKS Endpoint\n(Public Keys)

    C->>API: GET /api/profile\nAuthorization: Bearer eyJ...

    API->>API: Split token → header.payload.signature

    API->>API: Decode header → { alg: "RS256", kid: "key-001" }

    API->>JWKS: GET /.well-known/jwks.json\n(cached; refresh if kid unknown)
    JWKS-->>API: { keys: [{ kid: "key-001", n: "...", e: "AQAB" }] }

    API->>API: Verify signature ✅
    API->>API: Check exp > now() ✅
    API->>API: Check iss == expected ✅
    API->>API: Check aud == this service ✅

    API-->>C: 200 OK { profile data }
```

---

## JWT in Auth Architecture

```mermaid
graph TB
    subgraph "Auth Server"
        Login["🔑 POST /auth/login"]
        Refresh["🔄 POST /auth/refresh"]
        Revoke["🚫 POST /auth/revoke"]
        JWKSEndpoint["🔑 GET /.well-known/jwks.json"]
        PrivKey["🔐 Private Key\n(RS256)"]
        PubKey["🔓 Public Key\n(Published via JWKS)"]
    end

    subgraph "Resource Servers (Stateless)"
        API1["📦 Users API"]
        API2["📦 Orders API"]
        API3["📦 Products API"]
    end

    subgraph "Client"
        Browser["🌐 Browser\n(httpOnly cookie)"]
        Mobile["📱 Mobile\n(Secure storage)"]
    end

    subgraph "Token Blocklist (Optional)"
        Redis["⚡ Redis\n(jti blocklist for revocation)"]
    end

    Browser & Mobile -->|"POST /auth/login"| Login
    Login -->|"Sign with"| PrivKey
    Login -->|"access_token + refresh_token"| Browser & Mobile

    Browser & Mobile -->|"Bearer token"| API1 & API2 & API3
    API1 & API2 & API3 -->|"Verify sig with"| PubKey
    API1 & API2 & API3 -->|"Check jti revoked?"| Redis

    JWKSEndpoint --> PubKey

    style PrivKey fill:#DC2626,color:#fff
    style PubKey fill:#059669,color:#fff
```

---

## Access Token + Refresh Token Pattern

```mermaid
stateDiagram-v2
    [*] --> LoggedOut

    LoggedOut --> Active : POST /auth/login\nIssue AT (15min) + RT (7 days)
    Active --> Expired : Access token expires after 15min
    Expired --> Active : POST /auth/refresh\nNew AT issued (RT still valid)
    Expired --> LoggedOut : Refresh token expired\nor revoked
    Active --> LoggedOut : POST /auth/revoke\nRT revoked (logout)
```

---

## Data Model

```mermaid
erDiagram
    JWT_TOKEN {
        string jti PK
        string sub FK
        string iss
        string aud
        datetime iat
        datetime exp
        datetime nbf
        string alg
        string kid
        json custom_claims
    }

    SIGNING_KEY {
        string kid PK
        string algorithm
        text public_key
        text private_key_encrypted
        boolean is_active
        datetime created_at
        datetime rotated_at
    }

    REFRESH_TOKEN {
        string id PK
        string jti FK
        string user_id FK
        string family
        boolean revoked
        datetime expires_at
        datetime created_at
    }

    REVOCATION_LIST {
        string jti PK
        string reason
        datetime revoked_at
        datetime token_exp
    }

    USER {
        string id PK
        string email
        string role
    }

    USER ||--o{ JWT_TOKEN : "subject of"
    USER ||--o{ REFRESH_TOKEN : "owns"
    JWT_TOKEN ||--o| REFRESH_TOKEN : "paired with"
    JWT_TOKEN ||--o| REVOCATION_LIST : "may be in"
    SIGNING_KEY ||--o{ JWT_TOKEN : "signs"
```

---

## JWT vs Session Tokens

| Feature | JWT (Stateless) | Session Token (Stateful) |
|---------|-----------------|--------------------------|
| Server Storage | ❌ None needed | ✅ Session store (Redis) |
| Revocation | ⚠️ Needs blocklist | ✅ Instant (delete session) |
| Scalability | ✅ Horizontal scaling | ⚠️ Sticky sessions or shared store |
| Token Size | Larger (~500B) | Small (~32B) |
| Self-contained | ✅ Yes | ❌ No — needs DB lookup |
| Multi-service | ✅ Easy (share public key) | ⚠️ Needs central session store |
| Security on Leak | ⚠️ Valid until exp | ✅ Revoke immediately |

---

## Best Practices & Common Pitfalls

### ✅ Do This

| Category | Best Practice |
|----------|---------------|
| **Algorithm** | Use RS256 (asymmetric) for production; never use `none` |
| **Expiry** | Keep access tokens short-lived (5–60 min) |
| **Storage** | Store in `httpOnly`, `Secure` cookies — not `localStorage` |
| **Claims** | Validate `iss`, `aud`, `exp`, `nbf` on every request |
| **Secrets** | Never put sensitive data in payload (it's only encoded, not encrypted) |
| **Rotation** | Rotate signing keys periodically; use `kid` for smooth rotation |
| **Revocation** | Use a blocklist (Redis) for high-security logout scenarios |
| **JTI** | Include `jti` to prevent replay attacks |

### ❌ Common Pitfalls

```mermaid
graph LR
    P1["❌ alg: none\nSkips signature check!"] -->|"Fix"| F1["✅ Always specify alg\nReject 'none'"]
    P2["❌ Storing JWT in\nlocalStorage"] -->|"Fix"| F2["✅ httpOnly Secure cookie\nor in-memory"]
    P3["❌ Putting passwords/PII\nin payload"] -->|"Fix"| F3["✅ Only non-sensitive claims\n(sub, role, permissions)"]
    P4["❌ Long expiry\n(7 days for access token)"] -->|"Fix"| F4["✅ Short AT (15min)\n+ Refresh token flow"]
    P5["❌ Not validating aud\nand iss"] -->|"Fix"| F5["✅ Validate ALL\nstandard claims"]
```

---

← [OAuth 2.0](../oauth/README.md) | [Back to Home](../../README.md)
