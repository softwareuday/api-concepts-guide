# 🔐 Authentication — Complete Guide

This section covers modern API authentication patterns.

| Topic | Description |
|-------|-------------|
| [OAuth 2.0](./oauth/README.md) | Authorization framework — grant types, flows, token lifecycle |
| [JWT](./jwt/README.md) | JSON Web Tokens — structure, signing, verification, best practices |

## Quick Overview

```mermaid
graph TD
    Auth["🔐 API Authentication"]

    Auth --> OAuth["OAuth 2.0\n(Authorization Framework)"]
    Auth --> JWT["JWT\n(Token Format)"]
    Auth --> OIDC["OpenID Connect\n(Authentication on top of OAuth)"]
    Auth --> APIKey["API Keys\n(Simple service authentication)"]

    OAuth --> AC["Auth Code Flow\n(Web Apps)"]
    OAuth --> PKCE["Auth Code + PKCE\n(SPAs / Mobile)"]
    OAuth --> CC["Client Credentials\n(M2M)"]

    JWT --> HS["HS256\n(Symmetric)"]
    JWT --> RS["RS256\n(Asymmetric — Recommended)"]
    JWT --> ES["ES256\n(Elliptic Curve)"]
```

← [Back to Home](../README.md)
