# Authentication & Authorization

> Securing distributed systems with OAuth2, OIDC, and JWT.

## Prerequisites
- [REST API Design](../backend/rest-api-design.md)
- [Redis Caching](../backend/redis-caching.md) — for token blacklisting.

## What Is It?
- **Authentication (AuthN)**: Identifying the user (Identity).
- **Authorization (AuthZ)**: Determining permissions (Access).

## How It Works: The Expert View

### 1. The OAuth2 Framework
OAuth2 is not a single protocol but a framework for **delegated authorization**.
- **Roles**: Resource Owner (User), Client (App), Authorization Server, Resource Server (API).
- **Grant Types**:
  - **Authorization Code**: The most secure. Used for web/mobile apps. Uses a "code" to exchange for a token on the backend.
  - **Client Credentials**: For machine-to-machine communication (no user involved).
  - **Refresh Tokens**: Long-lived tokens used to get new Access Tokens without the user re-logging.

### 2. OIDC (OpenID Connect)
An identity layer on top of OAuth2. While OAuth2 is about *access*, OIDC is about *identity*. It introduces the **ID Token**, which contains user profile information in JWT format.

### 3. JWT Security (The "Gotchas")
- **Signing Algorithms**: `HS256` (Symmetric - same secret for sign/verify) vs. `RS256` (Asymmetric - Private key signs, Public key verifies). `RS256` is preferred for microservices so the API doesn't need the private secret.
- **The `none` Algorithm Attack**: Historically, some libraries accepted `{"alg": "none"}` in the header, bypassing verification. **Always** specify the allowed algorithms in your code.
- **Storage**: Never store JWTs in `localStorage` (vulnerable to XSS). Use `HttpOnly, Secure, SameSite=Strict` cookies.

## Key Concepts (Expert Depth)

### Token Revocation
Since JWTs are stateless, you can't "kill" them.
- **Solution 1: Short Expiry**: Keep access tokens short (e.g., 5-15 mins).
- **Solution 2: Blacklisting**: Store revoked token IDs (`jti`) in Redis until they expire. Check Redis on every request.
- **Solution 3: Refresh Tokens**: Store refresh tokens in the DB. To "log out," delete the refresh token so the user can't get a new access token.

### RBAC vs. ABAC vs. ReBAC
- **RBAC (Role-Based)**: `if user.role == 'admin'`. Simple but rigid.
- **ABAC (Attribute-Based)**: `if user.age > 18 and resource.status == 'public'`. Very flexible.
- **ReBAC (Relationship-Based)**: `if user in resource.folder.members`. Used by Google Drive and Notion (see **Google Zanzibar**).

## When To Use It
- **OAuth2/OIDC**: When you need "Login with Google/GitHub" or have multiple microservices.
- **Simple JWT**: For small, standalone mobile/web apps.
- **Sessions**: For monolithic web apps where SEO and simple state management are priorities.

## Tradeoffs
- **State vs. Stateless**: Sessions are easy to revoke but hard to scale. JWTs scale perfectly but are hard to revoke.
- **Security vs. UX**: 2FA/MFA increases security but adds friction.

## Interview Angles
- **How to scale authentication?**: Discuss **Centralized Auth Services** and **Sticky Sessions** vs. **Shared Session Stores** (Redis).
- **Explain the OAuth2 Auth Code Flow**: Be ready to walk through the "redirect to login -> get code -> exchange code for token" dance.
- **JWT vs. Session**: When would you pick Sessions? (When you need absolute control over logout/revocation and aren't worried about horizontal scaling).

## Code Example: JWT Decoding with Public Key (RS256)
```python
import jwt

# The Resource Server only needs the Public Key
PUBLIC_KEY = """-----BEGIN PUBLIC KEY-----
...
-----END PUBLIC KEY-----"""

def verify_and_decode(token):
    try:
        # Specifying 'algorithms' is CRITICAL for security
        payload = jwt.decode(
            token, 
            PUBLIC_KEY, 
            algorithms=["RS256"],
            audience="my-api-audience",
            issuer="my-auth-server"
        )
        return payload
    except jwt.ExpiredSignatureError:
        return "Expired"
    except jwt.InvalidTokenError:
        return "Invalid"
```

## Further Reading
- [OAuth2.com - Detailed Guides](https://oauth.net/2/)
- [Zanzibar: Google’s Consistent, Global Authorization System](https://research.google/pubs/pub48190/)
- [JWT Security Best Practices (IETF)](https://datatracker.ietf.org/doc/html/rfc8725)
