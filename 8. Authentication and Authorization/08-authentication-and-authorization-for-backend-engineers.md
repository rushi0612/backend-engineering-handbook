# Authentication and Authorization for Backend Engineers

**Video:** [Authentication and Authorization for Backend Engineers](https://www.youtube.com/watch?v=A95rliroC8Q&list=PLui3EUkuMTPgZcV0QhQrOcwMPcBCcd_Q1&index=8)

These independently written study notes follow the supplied video outline and timestamps. Explanations and examples are expanded for learning. Engineering clarifications are included where they help avoid common security misunderstandings.

## Contents

1. Authentication vs. authorization
2. Historical evolution
3. Sessions
4. JSON Web Tokens
5. JWT trade-offs and auth providers
6. Cookies
7. Authentication architecture types
8. Stateful vs. stateless authentication
9. Hybrid authentication
10. API keys
11. OAuth 1.0 and OAuth 2.0
12. OpenID Connect
13. Choosing an approach
14. Authorization and RBAC
15. Error messages and user enumeration
16. Timing attacks
17. Practical backend checklist
18. Quick revision and interview questions

---

## 1. Authentication vs. Authorization

**00:22 — Authentication and authorization summary**

### Authentication (AuthN): “Who are you?”

Authentication verifies the identity of a user, application, service, or other subject.

Examples:
- A user signs in with an email address and password.
- A user signs in with a passkey.
- A backend service proves its identity to another service.

After authentication, the application has an identity it can associate with the request.

### Authorization (AuthZ): “What can you do?”

Authorization determines whether an identified subject is allowed to perform a particular action on a particular resource.

Examples:
- A customer can view their own orders.
- A moderator can review reported content.
- An administrator can manage users.
- A normal user cannot access an admin-only endpoint.

| Authentication | Authorization |
|---|---|
| Verifies identity | Checks permissions |
| “Who are you?” | “What can you do?” |
| Login credential verification | Permission and resource checks |
| Common failure: `401` | Common failure: `403` |

**Remember:** A user can be authenticated but not authorized to perform a particular operation.

Typical flow:

```text
Request
  |
  v
Authenticate credential
  |
  v
Identify user
  |
  v
Check permission for action/resource
  |
  +---- Allowed ----> Execute operation
  |
  +---- Denied -----> 403 Forbidden
```

A `401` response generally means valid authentication credentials are missing or invalid. A `403` generally means the server refuses to authorize the requested action.

---

## 2. Historical Evolution of Authentication

**01:53 — Historical contexts**

Authentication evolved as communication and computing systems became larger and more distributed.

### Pre-industrial societies: human trust

In small communities, identity was established through familiarity, reputation, recognition, or personal introductions. This did not scale to remote communication or large populations.

### Medieval period: wax seals and physical tokens

Wax seals were used to indicate that a document came from a particular person or authority. This resembles the factor **something you possess**.

Limitations:
- A seal could be copied or forged.
- A stolen seal could be misused.
- The recipient needed a reliable way to recognize the genuine seal.

### Industrial era: telegraph and passphrases

Remote communication created a need to verify identity without meeting in person. Pre-agreed passphrases established that the sender knew a shared secret.

This introduced **something you know**. The weakness was that anyone who learned the secret could impersonate its owner.

### Mainframes and early computer passwords

Multi-user computer systems needed a way to distinguish users. MIT's Compatible Time-Sharing System (CTSS) is commonly associated with early computer password protection in the 1960s.

A well-known password-file exposure incident demonstrated why storing passwords as readable plaintext is dangerous.

**Core principle: Never store passwords in plaintext.**

### Password hashing

A password-hashing algorithm transforms a password into a stored hash. Modern choices include:
- Argon2id
- bcrypt
- scrypt
- PBKDF2

Password hashing uses a unique salt and a configurable computational cost. During login, the submitted password is checked using the password-hashing library's verification function.

```text
Registration:
Password -> password hash + unique salt -> store hash

Login:
Submitted password + stored hash -> verify -> accept/reject
```

**Engineering note:** A fast general-purpose hash such as SHA-256 should not be used alone for password storage. Password hashing should be deliberately expensive to slow large-scale guessing attacks.

### 1970s: cryptography and key exchange

Important developments:
- **Diffie–Hellman:** Allows two parties to establish a shared secret over an insecure channel.
- **Public-key cryptography:** Uses related public and private keys.
- **Kerberos:** Uses tickets and a trusted authentication service for network authentication.

Diffie–Hellman is a key-agreement method, not a complete authentication system by itself. Additional mechanisms are needed to verify who controls the keys.

### Multi-factor authentication (MFA)

MFA combines two or more different factor categories.

| Factor | Examples |
|---|---|
| Something you know | Password, PIN |
| Something you have | Security key, smart card, authenticator device |
| Something you are | Fingerprint, face recognition |

Two passwords are not two-factor authentication because both belong to the same category.

### Modern and emerging approaches

- OAuth 2.0: delegated authorization.
- OpenID Connect (OIDC): authentication layer built on OAuth 2.0.
- JWT: compact token format for claims.
- Zero trust: verify access requests rather than trusting a request merely because it comes from an internal network.
- WebAuthn/passkeys: public-key-based passwordless authentication.
- Decentralized identity: approaches that give people more control over identity credentials.
- Post-quantum cryptography: algorithms designed to resist attacks from sufficiently capable quantum computers.

These technologies solve different problems and are not interchangeable.

---

## 3. Sessions: Stateful Authentication

**19:03 — Session-based authentication**

### Why sessions exist

HTTP is stateless. Each request is independent; HTTP does not automatically remember that a previous request came from a logged-in user.

For example:

```text
POST /login
GET  /profile
GET  /orders
```

A session provides continuity across requests.

### Session workflow

1. User submits credentials.
2. Server verifies credentials.
3. Server creates a session with a unique, unpredictable session ID.
4. Server stores session data in a session store.
5. Server sends the session ID in a cookie.
6. Browser sends the cookie with matching later requests.
7. Server looks up the session and identifies the user.

```text
Browser                   Backend                  Session Store
   |                         |                           |
   |---- POST /login ------->|                           |
   |                         |-- verify credentials      |
   |                         |-- create session -------->|
   |                         |<-- session stored --------|
   |<--- Set-Cookie ---------|                           |
   |                                                     |
   |---- GET /profile + cookie ------------------------->|
   |                         |-- lookup session -------->|
   |                         |<-- session data ----------|
   |<--- profile response ---|                           |
```

### What can a session contain?

- User ID
- Session creation time
- Expiration time
- Authentication state
- Relevant security metadata
- Device/session information, if needed

Avoid storing unnecessary sensitive information.

### Session ID security

A session ID is effectively a bearer credential: anyone who steals it may be able to use the session.

It should be:
- Cryptographically unpredictable.
- Generated using a secure random-number generator.
- Transmitted only over HTTPS.
- Protected from JavaScript access where possible.
- Expired and invalidated when appropriate.

### Session storage

| Storage | Characteristics |
|---|---|
| Application memory | Simple, but lost on restart and not shared across instances |
| Files | Can be difficult to share across multiple servers |
| Database | Durable, but can add database load and latency |
| Redis/Memcached | Fast shared storage; useful for distributed applications |

Redis is commonly used because it offers fast in-memory access and supports expiration.

### Expiration, logout, and session rotation

- **Idle timeout:** Expire after a period of inactivity.
- **Absolute timeout:** Expire after a maximum total lifetime.
- **Logout:** Invalidate server-side session and clear/expire the browser cookie.
- **Session rotation:** Issue a new session ID after login or privilege changes to reduce session-fixation risk.

---

## 4. JSON Web Tokens (JWT)

**25:41 — JWT, advantages and disadvantages**

### What is a JWT?

A JSON Web Token is a compact format for carrying claims between parties. A signed JWT allows a receiver to verify that its contents have not been modified without the signing key.

JWT is a token format, not an authentication system by itself.

### Three parts

A typical signed JWT contains three Base64URL-encoded parts separated by dots:

```text
header.payload.signature
```

**Header:**

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload:**

```json
{
  "sub": "user_123",
  "iat": 1795600000,
  "exp": 1795603600,
  "role": "user"
}
```

Common claims:

| Claim | Meaning |
|---|---|
| `iss` | Issuer |
| `sub` | Subject, often user ID |
| `aud` | Intended audience |
| `exp` | Expiration time |
| `nbf` | Not valid before |
| `iat` | Issued-at time |
| `jti` | Unique token ID |

**Signature:** Created using the encoded header and payload plus a signing key. For HMAC-based JWTs, conceptually:

```text
signature = HMAC(
  secret_key,
  base64url(header) + "." + base64url(payload)
)
```

The receiver verifies the signature before trusting claims.

### Base64URL is not encryption

A normal signed JWT is encoded and signed, not encrypted. Anyone who obtains it can decode and read the header and payload.

Therefore:
- Never put passwords in a JWT.
- Do not place confidential personal data in ordinary JWT claims.
- Use HTTPS.
- Use encryption separately if confidentiality is required.

A signed JWT protects integrity, not confidentiality.

### Typical JWT flow

1. User submits credentials.
2. Server verifies them.
3. Server creates and signs a token.
4. Client stores the token using an appropriate security strategy.
5. Client sends it with later requests.
6. Server verifies the signature and validates claims.
7. Backend uses the verified identity and permissions to decide whether to process the request.

```http
Authorization: Bearer <access_token>
```

### What must the server validate?

- Signature.
- An explicitly allowed signing algorithm.
- Issuer (`iss`), when used.
- Audience (`aud`), when used.
- Expiration (`exp`).
- Not-before (`nbf`), when used.
- Expected token type and intended use.
- Relevant application-specific claims.

Use a maintained JWT library. Do not implement cryptographic verification yourself.

### Advantages

- A service can verify a token without retrieving a session record for every request.
- Multiple services can verify tokens using trusted key material.
- Useful in distributed APIs and service architectures.
- Standard claims provide a common structure.

### Disadvantages

- A stolen token may be used until it expires or is rejected.
- Individual token revocation is harder in a fully stateless design.
- Claims can become stale when roles or account status change.
- Large tokens increase request size.
- Key rotation and validation configuration need careful management.

### Access tokens and refresh tokens

- **Access token:** Sent to protected APIs; usually short-lived.
- **Refresh token:** Used to obtain a new access token without making the user sign in again.

Refresh tokens are powerful credentials. Protect them with secure storage, rotation, reuse detection, and revocation where appropriate.

### Revocation strategies

1. Keep access tokens short-lived.
2. Revoke or rotate refresh tokens.
3. Maintain a denylist of revoked token IDs (`jti`) until expiry.
4. Track token/session versions or account security state.
5. Rotate signing keys for broad invalidation when necessary.

A denylist introduces a state lookup, so that part of the design is no longer fully stateless.

Changing a signing key is not a routine per-user logout mechanism; it can invalidate many users' tokens at once.

---

## 5. JWT Trade-offs and Authentication Providers

**34:33 — Solutions for JWT issues/cons**  
**37:12 — Authentication providers such as OAuth and Clerk**

JWTs reduce the need for a central session lookup on every request, but immediate revocation and permission changes become harder.

A hybrid design may use:
- Short-lived JWT access tokens.
- Server-tracked refresh tokens.
- Redis for revoked token IDs or session state.
- Fresh account/session checks for sensitive actions.

Services such as Clerk and other identity providers may provide sign-up, sign-in, password reset, email verification, social login, MFA, session management, token issuance, and user management.

Using an identity provider does not remove the backend's responsibility for authorization. The backend must still verify incoming tokens and enforce permissions on protected resources.

---

## 6. Cookies

**38:23 — Cookies**

A cookie is a small piece of data stored by the browser. A server can instruct the browser to store it using the `Set-Cookie` response header.

```http
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax; Path=/
```

The browser may automatically send it in the `Cookie` request header when the request matches the cookie's scope.

### Important cookie attributes

| Attribute | Purpose |
|---|---|
| `HttpOnly` | Prevents ordinary client-side JavaScript from reading the cookie |
| `Secure` | Sends the cookie only over HTTPS |
| `SameSite` | Controls when cookies are sent in cross-site contexts |
| `Path` | Restricts request paths |
| `Domain` | Controls which hosts can receive the cookie |
| `Max-Age` / `Expires` | Controls cookie lifetime |

### HttpOnly

Helps prevent JavaScript from reading a session cookie through `document.cookie`. It does not prevent every consequence of XSS; malicious scripts may still perform actions in the victim's browser.

### Secure

Ensures the browser sends the cookie only over HTTPS. Use HTTPS throughout the application.

### SameSite and CSRF

Because browsers automatically attach cookies, cookie-authenticated applications can be exposed to cross-site request forgery (CSRF).

`SameSite=Lax` or `Strict` can reduce some cross-site cookie sending. `SameSite=None` is used when cross-site cookie use is required and must be paired with `Secure`.

For sensitive applications, use a complete CSRF defense appropriate to the architecture, such as anti-CSRF tokens and origin checks.

### Cookie vs. localStorage

| Feature | HttpOnly cookie | localStorage |
|---|---|---|
| Automatically sent with matching requests | Yes | No |
| Readable by JavaScript | No, when HttpOnly | Yes |
| CSRF considerations | Important | Less exposed to classic cookie-based CSRF |
| XSS token theft | HttpOnly reduces direct token reading | JavaScript can read stored values |
| Common use | Browser sessions | Client-side application data |

There is no universal storage choice. Choose based on the threat model and application architecture.

---

## 7. Major Authentication Architecture Types

**41:09 — Types of authentication**

| Type | Mechanism | Advantages | Disadvantages / common use |
|---|---|---|---|
| Stateful/session-based | Server stores session; client sends session ID | Central control, easier session invalidation | Requires shared storage; common for browser apps/SaaS |
| Stateless/token-based | Server verifies signed token and claims | Distributed verification | Revocation and stale claims need design; common in distributed APIs |
| API key | Client sends generated secret identifying an app/integration | Simple programmatic access | Long-lived key exposure risk; common for integrations |
| OAuth 2.0 | Client gets scoped access to a resource | Delegated access without sharing user password | More protocol complexity |
| OIDC | Adds identity layer to OAuth 2.0 | Standardized sign-in and identity claims | Requires correct token validation |

**Important:** OAuth 2.0 is primarily an authorization framework, not a login protocol by itself. OIDC adds standardized authentication and identity information.

---

## 8. Stateful Authentication

**42:06 — Stateful authentication**

The server maintains information about authenticated sessions.

Flow:
1. User submits credentials.
2. Server verifies credentials.
3. Server creates a session record.
4. Server returns a session ID, usually in a cookie.
5. Browser sends the cookie on later requests.
6. Server retrieves the session and identifies the user.

Advantages:
- Sessions can be invalidated centrally.
- Administrators can manage active sessions.
- Account-status changes can take effect quickly when checked against current state.
- Logout can invalidate the session immediately.

Disadvantages:
- Session storage must be operated and monitored.
- Multiple application instances need shared session state.
- Cross-region replication can add latency and consistency challenges.
- Session-store outages can affect authentication.

It is often a strong choice for browser applications where centralized session control is valuable.

---

## 9. Stateless Authentication

**44:36 — Stateless authentication**

The API validates a signed token without retrieving a session record for every request.

Flow:
1. User submits credentials.
2. Server verifies credentials.
3. Server issues a signed access token.
4. Client sends it with later requests.
5. API validates signature and claims.
6. API processes the request if identity and permissions are acceptable.

Advantages:
- No mandatory central session lookup for basic token validation.
- Multiple services can verify tokens using trusted keys.
- Useful for distributed APIs.
- Can reduce session-store load.

Disadvantages:
- Immediate revocation is harder.
- Claims can become stale.
- Stolen tokens can be replayed until expiry or rejection.
- Key distribution and rotation need careful management.

It can be useful for distributed APIs and mobile clients when the token lifecycle and revocation strategy are well designed.

---

## 10. Stateful vs. Stateless: How to Choose

**47:05 — Pros and cons; where to use what**

| Decision factor | Stateful sessions | Stateless tokens |
|---|---|---|
| Immediate logout/revocation | Straightforward with shared store | Requires additional design |
| Central lookup per request | Usually yes | Not required for basic signature verification |
| Distributed verification | Shared session infrastructure needed | Often easier with trusted signing keys |
| Permission changes | Can use current server-side state | Existing claims may remain stale |
| Operational focus | Session-store availability and scaling | Key management, token lifecycle, revocation |
| Browser use | Very common | Also possible |
| Mobile/API use | Possible | Common |

Choose sessions when centralized control and immediate revocation matter. Choose signed access tokens when distributed verification is useful and the team can manage short lifetimes, refresh tokens, and revocation.

Do not choose JWT merely because it is popular or because stateless systems are assumed to scale better. It is an architectural trade-off.

---

## 11. Hybrid Authentication

**49:38 — The hybrid solution**

Hybrid authentication combines token-based verification with server-side state.

Example:
- Use short-lived JWT access tokens.
- Store refresh-token records server-side.
- Rotate refresh tokens when used.
- Revoke refresh tokens after logout or suspicious activity.
- Use a denylist for selected access tokens when immediate rejection is required.

This provides control but adds state, infrastructure, and operational complexity.

---

## 12. API Key-Based Authentication

**50:25 — API key authentication**  
**54:12 — Advantages of API key authentication**

An API key is a secret string used to identify or authorize an application, developer, or integration when it calls an API.

Example:

```http
GET /v1/reports
X-API-Key: <api_key>
```

Some APIs use an `Authorization` header instead.

### How it works

1. A developer or customer creates a key.
2. The provider generates a cryptographically random value.
3. The client stores it securely.
4. The client sends it with API requests.
5. The server validates the key and applies restrictions.

An API key often identifies an application or integration rather than an individual human user.

A key may be associated with:
- Account or organization.
- Allowed scopes.
- Rate limits.
- Expiration and rotation policy.
- Usage metadata.
- Test or production environment.

### Advantages

- Simple to implement and use.
- Useful for server-to-server integrations.
- Easy to associate with a customer or application.
- Supports per-key rate limits and usage tracking.

### Risks and protections

- A leaked key can be reused by an attacker.
- Long-lived keys may remain valid after exposure.
- Keys embedded in public frontend code are not secret.
- An unrestricted key can provide excessive access.

Protect keys by generating them securely, scoping permissions, supporting expiration and rotation, revoking compromised keys, using HTTPS, monitoring usage, and never committing secrets to Git. Store only a hash of the key when practical, and show the raw key only at creation.

**Do not put a private API key in React/browser JavaScript or a mobile application bundle.** Public clients can be inspected by users.

---

## 13. OAuth 1.0 and the Delegation Problem

**58:01 — OAuth 1.0**

Imagine a travel application wants to read a user's travel-related emails to find booking confirmations.

Asking the user for their email password is unsafe:
- The third-party app receives the primary password.
- The password may grant much more access than required.
- The user cannot easily revoke only this app's access.
- The third-party app could store or misuse the password.

OAuth introduced delegated access: the user authorizes an application to access specific resources without giving the application the account password.

OAuth 1.0, published in 2007, used signed requests and a more complex protocol. OAuth 1.0a addressed an important security issue in the original specification. OAuth 2.0 later introduced a more flexible authorization framework.

---

## 14. OAuth 2.0

**01:07:46 — OAuth 2.0**

OAuth 2.0 allows a client application to obtain limited access to a resource on behalf of a resource owner without receiving the owner's password.

### Four main roles

| Role | Responsibility | Example |
|---|---|---|
| Resource Owner | Owns the protected data and can grant access | User |
| Client | Requests access to the resource | Calendar app |
| Authorization Server | Obtains authorization and issues tokens | Identity/authorization provider |
| Resource Server | Hosts the protected API/data | Calendar API |

### Conceptual flow

```text
User             Client App          Authorization Server       Resource API
 |                    |                        |                       |
 |--- use app ------->|                        |                       |
 |                    |--- authorization ----->|                       |
 |<------------------- redirect / sign-in -----|                       |
 |--- authenticate and consent -------------->|                       |
 |                    |<--- authorization code |                       |
 |                    |--- exchange code ----->|                       |
 |                    |<--- access token ------|                       |
 |                    |----------------------------------------------->|
 |                    |             access token                       |
 |                    |<-----------------------------------------------|
```

Exact steps depend on the flow and client type.

### Scopes

A scope describes the access a client requests. Examples:
- `profile.read`
- `calendar.read`
- `files.read`
- `messages.send`

The authorization server and resource server define what each scope permits.

Use the **least privilege** principle: request only permissions needed for the feature.

### Main OAuth 2.0 flows

**A. Authorization Code Flow**

The client receives an authorization code and exchanges it for tokens. For modern browser-based and native-app scenarios, use Authorization Code with **PKCE** where applicable. PKCE protects the code exchange against interception and injection attacks.

**B. Implicit Flow**

Historically designed for browser apps that could not safely keep a client secret. It exposed access tokens through the browser redirect flow and has security limitations.

Modern guidance: the implicit flow is generally discouraged for new applications. Prefer Authorization Code with PKCE.

**C. Client Credentials Flow**

Used for machine-to-machine communication when a service acts on its own behalf rather than on behalf of an end user.

```text
Billing service -> client credentials -> Authorization server
Billing service <- access token -------- Authorization server
Billing service -> token --------------> Internal API
```

**D. Device Authorization Flow (Device Code)**

Designed for devices with limited input capabilities, such as smart TVs or command-line devices.

1. Device requests a device code and user code.
2. Device displays a verification URL and user code.
3. User opens the URL on another device and signs in.
4. User approves the request.
5. Original device polls the authorization server and receives a token when authorization is complete.

### Bearer tokens

A bearer token is a credential: whoever possesses it can use it, subject to its scope and restrictions.

Protect tokens as secrets, use HTTPS, keep lifetimes appropriate, and avoid exposing tokens in logs, URLs, analytics, or error reports.

---

## 15. OpenID Connect (OIDC)

**01:10:16 — OpenID Connect: solving OAuth 2.0's authentication gap**

OAuth 2.0 is designed for delegated authorization. It answers a question such as: “Can this application access this resource?”

OAuth 2.0 alone does not define a standard way for a client to verify the end user's identity.

OIDC adds an identity layer on top of OAuth 2.0.

### ID Token

OIDC introduces an **ID Token**, commonly a JWT, containing identity-related claims.

```json
{
  "iss": "https://identity.example.com",
  "sub": "user_123",
  "aud": "client_456",
  "exp": 1795603600,
  "iat": 1795600000,
  "name": "Example User",
  "email": "user@example.com"
}
```

The exact claims depend on provider and scopes.

### Access token vs. ID token

| Access token | ID token |
|---|---|
| Used to access a protected API/resource | Communicates authentication/identity information to the client |
| Intended for a resource server | Intended for the OIDC client |
| Carries authorization-related scope/permissions | Carries identity claims |
| Audience should match resource server | Audience should identify the client |

Do not send an ID token to an API as if it were an access token unless the API is explicitly designed for that purpose.

### Simplified sign-in flow

1. User chooses “Sign in with Google.”
2. Application redirects to the identity provider.
3. User authenticates with the provider.
4. Provider returns an authorization response.
5. Client obtains tokens through the appropriate flow.
6. Client validates the ID token according to OIDC requirements.
7. Application establishes its own session or uses the provider's supported session mechanism.

OIDC clients validate the signature, issuer, audience, expiry, nonce when used, and other protocol requirements. Use a trusted OIDC library.

---

## 16. Which Authentication Approach Should You Choose?

**01:17:20 — Which auth to choose when?**

| Scenario | Common approach | Reason |
|---|---|---|
| Traditional browser app | Server-side sessions with secure cookies | Central session control and browser support |
| Browser app using identity provider | OIDC login, then secure application session | Standard external identity |
| Mobile app | OAuth/OIDC Authorization Code with PKCE | Suitable for public clients |
| Third-party app accessing user data | OAuth 2.0 | Delegated, scoped access |
| Backend service calling another service | Client Credentials or workload identity | Machine-to-machine identity |
| Developer integrating with a simple API | Scoped API key, where appropriate | Straightforward programmatic access |
| Distributed APIs | Short-lived signed access tokens or centralized session validation | Depends on trust and revocation requirements |

Ask:
1. Is the client a browser, mobile app, backend service, or third-party integration?
2. Is a human user involved?
3. Does the application need delegated access to another service?
4. How quickly must logout or revocation take effect?
5. How many services need to validate the credential?
6. What is the risk if a token or key is stolen?
7. Can the team operate the required infrastructure safely?

There is no single best authentication method for every system.

---

## 17. Authorization and Role-Based Access Control (RBAC)

**01:19:18 — Authorization**

### Why authorization is necessary

Imagine an application with Customer, Moderator, and Administrator users. They may all be authenticated, but they should not have the same permissions.

### Role-Based Access Control

RBAC assigns permissions to roles and assigns users to those roles.

Example roles:
- `user`
- `moderator`
- `admin`

Example permissions:
- `user.read`
- `user.update`
- `product.create`
- `product.delete`
- `order.read`
- `report.review`

| Role | Example permissions |
|---|---|
| User | Read/update own profile, read own orders |
| Moderator | Review reports, hide reported content |
| Admin | Manage users, create/delete products, manage settings |

### RBAC workflow

1. User authenticates.
2. Backend identifies the user.
3. Application obtains the user's role or permissions.
4. Authorization middleware checks the requested action.
5. If allowed, request continues.
6. If denied, backend returns `403 Forbidden`.

```text
Request
  |
  v
Authentication middleware
  |
  v
Identify user
  |
  v
Authorization middleware
  |
  +---- Allowed ----> Controller/service
  |
  +---- Denied -----> 403 Forbidden
```

### Simplified Express example

```js
function requireRole(...allowedRoles) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        message: "Authentication required"
      });
    }

    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        message: "Forbidden"
      });
    }

    next();
  };
}
```

Example route:

```js
app.delete(
  "/api/users/:id",
  authenticate,
  requireRole("admin"),
  deleteUser
);
```

This is a teaching example. Production systems should also check resource ownership and fine-grained permissions.

### Resource ownership

A user allowed to read orders should not automatically be able to read every customer's order.

The backend must check:
- Does the user have permission to read orders?
- Does the requested order belong to this user?
- Does the user have an elevated permission, such as admin?

```js
if (order.userId !== req.user.id && req.user.role !== "admin") {
  return res.status(403).json({
    message: "Forbidden"
  });
}
```

### Other authorization models

- **RBAC:** Permissions are assigned to roles.
- **ABAC:** Decisions depend on attributes such as department, location, resource owner, or time.
- **ReBAC:** Decisions depend on relationships such as owner, member, or collaborator.

RBAC is a useful starting point; complex applications may combine models.

**Never rely on frontend-only authorization.** Hiding an Admin button in React is not security. Users can call APIs directly using browser tools, curl, or Postman. Every protected backend operation must enforce authorization on the server.

---

## 18. Authentication Error Messages and User Enumeration

**01:27:44 — Error messages and timing attacks**

### What is user enumeration?

User enumeration occurs when an attacker discovers which usernames or email addresses are registered.

Unsafe responses:

```text
Email not found
Incorrect password
```

These messages reveal whether an account exists. Attackers can use the information for targeted phishing, credential stuffing, or password attacks.

### Generic failure messages

A safer public response is:

```json
{
  "message": "Invalid email or password"
}
```

Use the same public message for unknown email and incorrect password. The backend can record the precise reason in protected internal logs, but should never log passwords, tokens, or other secrets.

Generic messages alone do not eliminate enumeration. Timing, status codes, response sizes, and other observable behavior should also be considered.

---

## 19. Timing Attacks

**01:27:44 — Timing attacks**

A timing attack uses differences in response time to infer information about a system.

Example:
- Unknown email is rejected immediately.
- Existing email causes expensive password-hash verification.
- The responses have noticeably different durations.

```text
Unknown email:
Lookup user -> return error
Example total: 20 ms

Existing email + wrong password:
Lookup user -> verify password hash -> return error
Example total: 220 ms
```

If the difference is consistent, an attacker can send many requests and statistically infer valid accounts.

### Defenses

1. **Generic error messages:** Do not reveal whether account or password was incorrect.
2. **Comparable password-hash work:** For an unknown user, verify against a fixed dummy password hash using the same algorithm and cost.
3. **Constant-time comparison where appropriate:** Use vetted cryptographic library functions for secret comparisons.
4. **Rate limiting:** Apply limits per account identifier, IP, device, or risk signal, while considering shared networks.
5. **Monitoring:** Detect repeated failures, credential stuffing, and unusual login patterns.
6. **MFA/passkeys:** Reduce the impact of stolen or guessed passwords.

**Engineering note:** Adding a fixed `setTimeout` or `time.Sleep` is not a reliable general solution. Network latency varies, and attackers can average many measurements. Prefer comparable password-hash work, vetted constant-time functions, rate limiting, and monitoring. Avoid large deliberate delays that make login endpoints easy denial-of-service targets.

### Constant-time comparison

A naive string comparison may stop at the first different character. A vetted constant-time comparison aims to avoid content-dependent early exits that leak information through timing.

Use the constant-time function supplied by a trusted cryptographic library. Do not write your own cryptographic comparison routine.

---

## 20. Practical Backend Implementation Concepts

For a Node.js/Express backend, a typical endpoint set might be:

| Endpoint | Purpose |
|---|---|
| `POST /api/auth/register` | Create account |
| `POST /api/auth/login` | Verify credentials and establish session/token |
| `POST /api/auth/logout` | End session or revoke refresh credentials |
| `GET /api/auth/me` | Return current authenticated user |
| `POST /api/auth/refresh` | Exchange refresh token for new access token |
| `POST /api/auth/forgot-password` | Start password recovery |
| `POST /api/auth/reset-password` | Complete password recovery |

A common protected request pipeline:

```text
Request
  |
  v
Parse request
  |
  v
Authenticate credential
  |
  v
Attach verified user identity
  |
  v
Authorize role / permission / ownership
  |
  v
Validate request data
  |
  v
Controller and business logic
  |
  v
Response
```

The exact order of validation and authorization can vary. Sensitive business operations must not execute before required security checks.

### Login-system security checklist

- Hash passwords with Argon2id, bcrypt, scrypt, or PBKDF2.
- Use unique salts through the password-hashing library.
- Never store plaintext passwords.
- Use HTTPS.
- Use generic public login failure messages.
- Rate-limit login and password-reset attempts.
- Protect cookies with suitable `HttpOnly`, `Secure`, and `SameSite` attributes.
- Set session and token expiration.
- Implement logout and revocation correctly.
- Validate JWT signatures and claims with a maintained library.
- Keep signing keys and API secrets out of source control.
- Enforce authorization on the backend.
- Check resource ownership.
- Avoid logging passwords, access tokens, refresh tokens, or session IDs.
- Monitor suspicious authentication activity.

---

## 21. Quick Revision

| Concept | One-line explanation |
|---|---|
| Authentication | Verifies who the subject is |
| Authorization | Determines what the subject can access |
| Session | Server-side state linked to a session ID |
| Cookie | Browser storage that can automatically accompany requests |
| JWT | Compact token format that can carry signed claims |
| Access token | Credential used to access a protected resource |
| Refresh token | Credential used to obtain new access tokens |
| Stateful auth | Server maintains session state |
| Stateless token validation | Server verifies token without mandatory session lookup |
| Hybrid auth | Combines token verification with selected server-side state |
| API key | Secret identifying/authorizing an application or integration |
| OAuth 2.0 | Framework for delegated authorization |
| OIDC | Identity layer built on OAuth 2.0 |
| RBAC | Assigns permissions through roles |
| MFA | Uses multiple authentication-factor categories |
| User enumeration | Discovering valid accounts from application behavior |
| Timing attack | Inferring information from response-time differences |

### HTTP status reminders

| Status | Typical meaning |
|---|---|
| `200 OK` | Request succeeded |
| `201 Created` | Resource created |
| `400 Bad Request` | Request is malformed or invalid |
| `401 Unauthorized` | Authentication is missing or invalid |
| `403 Forbidden` | Request is not permitted |
| `404 Not Found` | Resource does not exist or is intentionally concealed |
| `429 Too Many Requests` | Rate limit exceeded |

---

## 22. Interview Questions and Answers

**1. What is the difference between authentication and authorization?**  
Authentication verifies identity. Authorization checks whether that identity has permission to perform an action.

**2. Why is HTTP called stateless?**  
HTTP does not automatically retain user-specific state between independent requests. Sessions, cookies, or tokens provide continuity.

**3. What is a session?**  
Server-side state associated with a client, usually identified by a unique session ID sent in a cookie.

**4. Where can sessions be stored?**  
Application memory, files, databases, Redis, or Memcached.

**5. What is a JWT?**  
A compact token format containing claims. A signed JWT lets a receiver verify integrity and validate claims.

**6. Is a JWT encrypted?**  
Not necessarily. A typical signed JWT is encoded and signed, not encrypted. Its payload can be decoded.

**7. What are the three parts of a JWT?**  
Header, payload, and signature.

**8. What is the difference between access and refresh tokens?**  
An access token is presented to a protected API. A refresh token obtains a new access token and needs strong protection.

**9. What is the main disadvantage of stateless JWT authentication?**  
Individual token revocation and immediate permission changes are harder without adding state or another control.

**10. What is hybrid authentication?**  
It combines token verification with server-side state, such as short-lived access tokens and server-tracked refresh tokens.

**11. What is an API key?**  
A generated secret used to identify or authorize an application or integration calling an API.

**12. What is OAuth 2.0?**  
An authorization framework that lets an application obtain scoped access to protected resources without receiving the user's password.

**13. What is the difference between OAuth 2.0 and OIDC?**  
OAuth 2.0 handles delegated authorization. OIDC adds standardized user authentication and identity claims.

**14. What is PKCE?**  
Proof Key for Code Exchange protects the OAuth authorization-code exchange, especially for public clients such as native apps.

**15. What is RBAC?**  
Role-Based Access Control assigns permissions to roles and assigns users to those roles.

**16. Why should authorization be checked on the backend?**  
Frontend checks can be bypassed. Users can call endpoints directly, so the backend must enforce permissions.

**17. What is user enumeration?**  
Discovering valid accounts by observing differences in login or recovery responses.

**18. What is a timing attack?**  
An attacker measures response-time differences to infer information about internal processing or secret values.

**19. Why should login errors be generic?**  
Messages such as “email not found” disclose whether an account exists. A generic message reduces this information leak.

**20. Is adding a fixed delay enough to prevent timing attacks?**  
No. Comparable password-hash work, vetted constant-time functions, rate limiting, and monitoring are stronger measures.

---

## 23. Study Checklist

- [ ] Explain authentication vs. authorization in your own words.
- [ ] Explain why HTTP is stateless.
- [ ] Draw the session-based login flow.
- [ ] Explain where session data can be stored.
- [ ] Explain the three parts of a JWT.
- [ ] Explain why Base64URL encoding is not encryption.
- [ ] Explain access-token and refresh-token responsibilities.
- [ ] Compare stateful and stateless authentication.
- [ ] Explain why a hybrid design may be useful.
- [ ] Explain what an API key identifies and how to protect it.
- [ ] Explain the four OAuth 2.0 roles.
- [ ] Explain Authorization Code with PKCE and Client Credentials.
- [ ] Explain the difference between OAuth 2.0 and OIDC.
- [ ] Explain RBAC and resource-ownership checks.
- [ ] Explain user enumeration and timing attacks.
- [ ] Describe how you would secure a login endpoint in a Node.js API.

---

## 24. References

- Original video: [Authentication and Authorization for Backend Engineers](https://www.youtube.com/watch?v=A95rliroC8Q&list=PLui3EUkuMTPgZcV0QhQrOcwMPcBCcd_Q1&index=8)
- [JSON Web Token — jwt.io](https://jwt.io/introduction)
- [OAuth 2.0 — RFC 6749](https://www.rfc-editor.org/rfc/rfc6749)
- [OAuth 2.0 Security Best Current Practice — RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [W3C WebAuthn](https://www.w3.org/TR/webauthn/)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

---

## Final takeaway

Authentication establishes a trusted identity. Authorization decides what that identity can access. Sessions, JWTs, cookies, API keys, OAuth 2.0, and OIDC are different building blocks that solve different parts of the identity and access problem.

A secure backend does not stop after login. It validates credentials and tokens correctly, protects session state, limits permissions, checks resource ownership, handles revocation, and avoids leaking account information through errors or timing differences.
