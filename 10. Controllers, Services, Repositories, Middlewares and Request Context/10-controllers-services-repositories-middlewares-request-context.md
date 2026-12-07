# What Are Controllers, Services, Repositories, Middlewares, and Request Context?

> **Backend Engineering Study Notes — Video 10**

## Source

- **Video:** [What are controllers, services, repositories, middlewares and request context?](https://www.youtube.com/watch?v=hyc-7w3pee8)
- **Topic:** Backend request lifecycle and separation of responsibilities
- **Notes prepared from:** The topic breakdown and timestamps supplied with the video.

---

## 1. The Request Life Cycle (Inside the Server)

**Video timestamp: 01:52**

When a client sends an HTTP request, it reaches the backend server through a network connection and a port. The server processes it through a sequence of steps before returning an HTTP response.

A typical request may pass through:

1. The server receives the request.
2. Middleware functions perform shared or cross-cutting tasks.
3. The route is matched.
4. A controller or handler reads and prepares the input.
5. The service performs business logic.
6. The repository reads or writes database data.
7. The result travels back through the application layers.
8. The controller sends the HTTP response.

### High-level request flow

```text
Client
  |
  | HTTP request
  v
Backend server / entry point
  |
  v
Middleware pipeline
  |
  v
Route matching
  |
  v
Controller / Handler
  |
  v
Service (business logic)
  |
  v
Repository (database access)
  |
  v
Database
  |
  | result
  v
Repository -> Service -> Controller
  |
  v
HTTP response
  |
  v
Client
```

This separation of responsibilities is called **separation of concerns**. Each layer has a focused job, making the application easier to understand, test, maintain, and debug.

### Why separate the layers?

Putting route matching, input validation, business rules, SQL queries, and response formatting into one large function makes the code difficult to change safely as the application grows.

Separating responsibilities helps because:

- A database query can change without rewriting HTTP response logic.
- Business rules can be tested without starting an HTTP server.
- The same service can be called by different controllers or background jobs.
- Errors are easier to locate because responsibilities are clearer.

> **Important:** This is a common architecture, not a mandatory framework rule. Small applications may combine some layers. The goal is clear responsibilities, not creating abstractions without a reason.

---

## 2. Handlers and Controllers

**Video timestamps: 03:01, 04:17**

A **handler** or **controller** is the entry point that handles a request for a matched route. For example, a `GET /users` request may be routed to a function that lists users.

Frameworks use different names. Express commonly calls these functions route handlers or controllers; other frameworks may use handlers, actions, or endpoint functions.

### Main responsibilities

#### 2.1 Receive request and response objects

The framework provides objects or equivalent values that let the handler inspect the incoming request and produce a response.

In Express:

- `req` represents the incoming request.
- `res` is used to send the response.
- `next` passes control to the next middleware or error handler.

#### 2.2 Extract input from the request

Input may come from several places:

| Input location | Example | Express access |
|---|---|---|
| Path parameter | `/users/42` | `req.params.id` |
| Query parameter | `/users?page=2` | `req.query.page` |
| Request body | JSON sent with POST | `req.body` |
| Header | `Authorization: Bearer ...` | `req.headers.authorization` |

The HTTP method often gives a clue about the request's purpose, but do not assume only POST, PUT, and PATCH requests have bodies or that GET requests can never carry one. Follow the API contract and HTTP semantics.

#### 2.3 Deserialization / binding

**Video timestamps: 10:07–11:15**

A client may send JSON text:

```json
{
  "name": "Asha",
  "age": 24
}
```

The backend needs to parse that representation into data structures its programming language can work with. This conversion is commonly called **deserialization** or **binding**.

- In JavaScript, JSON parsing produces ordinary objects and arrays.
- In Go, JSON can be decoded into a struct.
- In Python, JSON can be parsed into dictionaries and lists.

In Express, `express.json()` parses an incoming JSON request body and makes the parsed value available through `req.body`:

```js
import express from "express";

const app = express();

app.use(express.json());
```

Parsing is not validation. A JSON body can be syntactically valid but still contain missing fields, wrong values, or data that violates business rules.

#### 2.4 Validate the input

**Video timestamps: 13:50–14:15**

Validation checks whether received input follows the API's requirements.

For example, a create-user endpoint may require:

- `name` to be a non-empty string.
- `email` to have a valid email format.
- `age` to be a number within an allowed range.

Invalid client input should be rejected before it reaches business logic or database operations. Validate all untrusted input sources used by the endpoint, including path parameters, query parameters, headers, and request bodies.

#### 2.5 Transform the input

**Video timestamps: 14:15–18:25**

Transformation prepares valid input in a convenient and consistent form for downstream code.

Examples:

- Convert a page query parameter from a string to a number.
- Apply a default page size when the client omits it.
- Set a default sort order.
- Normalize an email address according to the application's policy.
- Convert a date string into a date value after validating its format.

Example:

```js
function buildListOptions(query) {
  const page = Number(query.page ?? 1);
  const limit = Number(query.limit ?? 20);

  return {
    page,
    limit,
    sortBy: query.sortBy ?? "createdAt",
    sortOrder: query.sortOrder ?? "desc",
  };
}
```

In production, validate these values and enforce limits before using them. For example, reject `NaN`, negative pages, and excessively large limits.

#### 2.6 Send the HTTP response

**Video timestamps: 25:12–26:48**

The controller translates the result of the application operation into an HTTP response. It typically decides the status code, response body shape, and relevant headers.

| Status | Meaning | Example |
|---|---|---|
| `200 OK` | Request succeeded | User list returned |
| `201 Created` | Resource created | New user created |
| `204 No Content` | Success with no response body | Resource deleted |
| `400 Bad Request` | Request is malformed or invalid | Invalid query syntax |
| `401 Unauthorized` | Authentication is missing or invalid | Missing/expired credentials |
| `403 Forbidden` | Caller is not allowed to perform the action | User lacks permission |
| `404 Not Found` | Resource or route was not found | User ID does not exist |
| `409 Conflict` | Request conflicts with current state | Email already registered |
| `422 Unprocessable Content` | Request content fails application validation | Field violates a business constraint |
| `429 Too Many Requests` | Rate limit exceeded | Too many requests |
| `500 Internal Server Error` | Unexpected server-side failure | Unhandled application error |

The exact choice between `400` and `422` depends on the API's conventions. Be consistent and document the behavior.

### Example: A thin Express controller

```js
export async function createUserController(req, res, next) {
  try {
    const input = {
      name: req.body.name,
      email: req.body.email,
    };

    const user = await userService.createUser(input);

    return res.status(201).json({
      success: true,
      data: user,
    });
  } catch (error) {
    next(error);
  }
}
```

This example assumes JSON parsing and input validation have already happened in earlier middleware. The controller coordinates HTTP input and output; it does not contain the database query or the full business workflow.

---

## 3. Services

**Video timestamps: 18:50, 20:17–21:15, 23:07–24:04**

The **service layer** contains the application's core business logic. It describes what the application needs to do to fulfil a use case.

A service should generally not depend directly on HTTP-specific objects such as Express `req` and `res`. This keeps business logic reusable outside an HTTP route.

### Main responsibilities

#### 3.1 Business logic and processing

Examples include:

- Calculating an order total.
- Applying a discount.
- Checking whether an account can perform an operation.
- Deciding whether an order can move to the next status.
- Preparing data before it is stored.

#### 3.2 Orchestration

**Video timestamp: 23:07**

A service may coordinate multiple repository operations to complete one business task.

For example, placing an order may require:

1. Fetching the customer.
2. Fetching the requested products.
3. Checking stock availability.
4. Calculating the total.
5. Creating the order.
6. Creating order items.
7. Updating stock.

The service coordinates these steps. When several database changes must succeed or fail together, use an appropriate database transaction.

#### 3.3 Calling external systems

A service may coordinate work with external systems, such as a payment provider, email service, shipping provider, or another internal service.

External calls need appropriate timeouts, error handling, and retry policies. Retrying a non-idempotent operation without protection can accidentally perform it more than once.

#### 3.4 Combining data

**Video timestamps: 23:12–23:20**

A service may combine results from different repositories to produce the data needed by a use case. For example, a dashboard service could obtain account details, recent orders, and summary totals, then combine them into one result.

### Example service

```js
export async function createUser(input) {
  const existingUser = await userRepository.findByEmail(input.email);

  if (existingUser) {
    const error = new Error("Email is already registered");
    error.statusCode = 409;
    throw error;
  }

  const user = await userRepository.create({
    name: input.name,
    email: input.email,
  });

  return user;
}
```

This demonstrates business-level coordination. A real application must also consider password handling, unique database constraints, transaction behavior, and safe error mapping.

### What should a service avoid?

- Reading directly from `req.body`.
- Sending HTTP responses with `res.json()`.
- Building SQL queries if database access is assigned to repositories.
- Duplicating the same business rules in multiple controllers.

---

## 4. Repositories (Database Layer)

**Video timestamps: 21:07–22:56, 24:14**

The **repository layer** is responsible for communicating with the database. It hides database-specific operations behind methods that describe the data operation.

### Main responsibilities

- **Data retrieval:** Find a user by ID or email, fetch products, or retrieve a customer's orders.
- **Data persistence:** Insert, update, or delete records.
- **Query construction and execution:** Build and execute database queries using SQL, an ORM, or a database driver.
- **Single responsibility:** Keep each repository method focused on one clear operation.

Examples:

```js
userRepository.findById(id);
userRepository.findByEmail(email);
userRepository.create(userData);
userRepository.updateById(id, updateData);
userRepository.deleteById(id);
```

### Example repository

```js
import db from "../db.js";

export const userRepository = {
  async findByEmail(email) {
    const result = await db.query(
      "SELECT id, name, email FROM users WHERE email = $1",
      [email]
    );

    return result.rows[0] ?? null;
  },

  async create(user) {
    const result = await db.query(
      `INSERT INTO users (name, email)
       VALUES ($1, $2)
       RETURNING id, name, email`,
      [user.name, user.email]
    );

    return result.rows[0];
  },
};
```

The `$1` and `$2` placeholders illustrate parameterized SQL for PostgreSQL. Parameterized queries help prevent SQL injection; do not build SQL by concatenating untrusted input.

### Service vs repository

| Service layer | Repository layer |
|---|---|
| Implements business use cases | Implements data access |
| Coordinates multiple operations | Performs focused database operations |
| Applies business rules | Constructs and executes queries |
| May call repositories and external services | Talks to the database |
| Should not need HTTP request/response objects | Should not decide HTTP status codes |

---

## 5. Middlewares

**Video timestamps: 26:52–27:52**

Middleware functions run during the request-response cycle. They can inspect or modify the request, perform shared work, end the response, or pass control to the next middleware or handler.

Middleware is useful for tasks shared across multiple routes, reducing duplicated code.

### How middleware works

**Video timestamp: 36:36**

In Express, middleware commonly receives:

- `req`: the request.
- `res`: the response.
- `next`: a function that passes control onward.

Example:

```js
function requestLogger(req, res, next) {
  console.log(`${req.method} ${req.originalUrl}`);
  next();
}
```

If middleware sends a response, it should not call `next()` afterward unless the framework-specific flow explicitly requires it. Calling `next()` passes control onward; it does not mean the current middleware has completed the whole request.

### Common middleware types

#### 5.1 Security middleware

**Video timestamps: 37:12–42:15**

Examples:

- **CORS:** Controls which browser origins are permitted to read responses from an API. CORS is a browser-enforced access policy, not authentication and not a general firewall.
- **Security headers:** Adds headers such as Content Security Policy where appropriate.
- **Authentication:** Verifies credentials or tokens and establishes the caller's identity for later handlers.

Authentication and authorization are different. Authentication establishes who the caller is; authorization checks what that caller is allowed to do.

#### 5.2 Rate-limiting middleware

**Video timestamps: 43:47–44:26**

Rate limiting restricts how many requests a client can make within a defined period. It can help reduce abuse, brute-force attempts, and accidental overload.

Rate limits may be based on an IP address, authenticated user, API key, or another identity. Behind proxies or load balancers, IP-based limiting must be configured carefully so the application does not trust spoofable forwarding headers.

#### 5.3 Logging and monitoring middleware

**Video timestamps: 45:58–46:39**

Logging middleware can record:

- HTTP method.
- Route or path.
- Response status.
- Request duration.
- Request ID.

Avoid logging passwords, access tokens, session cookies, payment details, or other sensitive data. Logging the entire request body is usually unsafe unless it is carefully filtered.

#### 5.4 Error-handling middleware

**Video timestamps: 47:49–48:19**

A centralized error handler converts application errors into consistent HTTP responses.

In Express, error-handling middleware has four parameters:

```js
function errorHandler(err, req, res, next) {
  const statusCode = err.statusCode ?? 500;

  res.status(statusCode).json({
    success: false,
    message:
      statusCode === 500
        ? "Internal server error"
        : err.message,
  });
}
```

Register the error handler after routes and other middleware that may pass errors to it.

Do not expose stack traces, SQL details, secrets, or internal implementation information to production clients. Log the detailed error securely on the server.

#### 5.5 Compression middleware

**Video timestamps: 48:38–49:15**

Compression reduces the size of eligible HTTP response bodies, which can reduce bandwidth usage. A server may use GZIP or Brotli depending on client support and infrastructure. Compression has CPU costs, so configure it according to response size, content type, and deployment environment.

### Middleware order matters

**Video timestamps: 36:24, 37:58–42:15**

Middleware runs in the order in which it is registered, subject to the framework's routing and error-handling rules. A typical Express application might be organized like this:

```js
app.use(cors(corsOptions));
app.use(requestLogger);
app.use(express.json());
app.use(authenticateRequest);

app.use("/api/users", userRoutes);

app.use(notFoundHandler);
app.use(errorHandler);
```

This is an illustrative order, not a universal rule:

- CORS middleware is commonly placed early so browser preflight requests can be handled.
- Logging is often placed early so failed and rejected requests are also recorded.
- Body parsing must run before handlers that need the parsed body.
- Authentication should be applied to routes that require it; public routes should remain accessible.
- A 404 handler belongs after the routes.
- The centralized error handler is normally registered last.

The video's summary describes global error handling as last. In Express, this means after routes and normal middleware, so errors can be forwarded to it.

---

## 6. Request Context

**Video timestamps: 51:23–51:56**

A **request context** is data associated with one particular request. It can carry information from early middleware to later middleware and handlers without repeatedly recalculating or re-fetching it.

The context is scoped to the lifetime of that request. It should not be used as shared global storage for unrelated requests.

### Common use cases

#### 6.1 Authentication information

**Video timestamps: 54:31–56:40**

After authentication middleware verifies a token, it may attach the authenticated user's identity and relevant claims to the request context.

```js
function attachUser(req, res, next) {
  // Assume authentication has already verified the token.
  req.user = {
    id: "user-123",
    role: "admin",
  };

  next();
}
```

A later handler can read `req.user` rather than verifying the same token again.

The example uses placeholder identity data to show the pattern. In a real system, user information must come from successfully verified credentials. Never trust a role or user ID supplied directly by the client.

#### 6.2 Request ID / correlation ID

**Video timestamps: 57:42–59:30**

A request ID is a unique identifier assigned to a request. It can be included in logs and propagated to downstream services.

```text
Client request
   |
   v
API Gateway       requestId = abc-123
   |
   v
User Service      requestId = abc-123
   |
   v
Order Service     requestId = abc-123
   |
   v
Payment Service   requestId = abc-123
```

This helps engineers trace one operation across multiple services. A request ID is for correlation and observability. It is not proof of identity and must not be treated as an authorization credential.

#### 6.3 Deadlines and cancellation

**Video timestamp: 59:30**

A request may have a deadline or cancellation signal. If the client disconnects or the operation times out, downstream work may be stopped where supported. This can prevent the server from wasting resources on work whose result is no longer needed.

Cancellation needs to be propagated deliberately. Not every database driver or external API client automatically stops work when the incoming request is cancelled.

### Request context mental model

```text
One incoming request
       |
       v
Create request context
       |
       +--> requestId
       |
       +--> authenticated user
       |
       +--> deadline / cancellation signal
       |
       v
Middleware -> Controller -> Service -> downstream calls
       |
       v
Request completes; context is no longer used
```

### Request context in different ecosystems

The exact API depends on the framework:

- Express applications often attach request-scoped values to `req`.
- Go commonly uses `context.Context` to carry deadlines, cancellation, and request-scoped values.
- Other frameworks provide their own request context or dependency-injection scope.

Do not confuse request context with a database transaction, a browser session, or globally shared application configuration.

---

## 7. Complete Example: How the Layers Work Together

Consider this endpoint:

```http
POST /api/users
Content-Type: application/json
```

Request body:

```json
{
  "name": "Asha",
  "email": "asha@example.com"
}
```

A simplified flow:

1. **Server:** Receives the HTTP request.
2. **CORS middleware:** Applies the configured browser-origin policy.
3. **Logger middleware:** Records method, route, and request ID.
4. **JSON parser:** Parses the JSON body.
5. **Authentication middleware:** Verifies credentials if this route requires authentication.
6. **Route:** Matches `POST /api/users`.
7. **Validation:** Checks that `name` and `email` satisfy the endpoint schema.
8. **Controller:** Extracts validated input and calls the service.
9. **Service:** Applies business rules, such as checking whether the email is already registered.
10. **Repository:** Executes parameterized database queries.
11. **Database:** Stores the new user and returns the created record.
12. **Service:** Returns the result to the controller.
13. **Controller:** Sends `201 Created` with a response body.
14. **Logging/monitoring:** Records the outcome and duration as appropriate.

```text
POST /api/users
      |
      v
Server
      |
      v
CORS -> Logger -> JSON Parser -> Authentication
      |
      v
Route matching
      |
      v
Validation
      |
      v
Controller
      |
      v
Service
      |
      v
Repository
      |
      v
Database
      |
      v
Repository -> Service -> Controller
      |
      v
201 Created + JSON response
```

---

## 8. Important Concepts to Keep Separate

| Concepts | Difference |
|---|---|
| Controller vs service | Controller handles HTTP input/output; service implements a business use case |
| Service vs repository | Service coordinates business operations; repository handles data access |
| Middleware vs controller | Middleware handles reusable request-pipeline tasks; controller handles a matched endpoint |
| Deserialization vs validation | Deserialization parses data; validation checks whether the parsed data is acceptable |
| Validation vs transformation | Validation checks input; transformation prepares accepted input for later use |
| Authentication vs authorization | Authentication identifies the caller; authorization checks permissions |
| Request ID vs user ID | Request ID traces one request; user ID identifies an account |
| Request context vs global state | Request context belongs to one request; global state may be shared across requests |

---

## 9. Practical Design Guidelines

1. Keep controllers relatively thin: receive validated input, call a service, and format the HTTP response.
2. Put business rules in services so they can be reused and tested independently of HTTP.
3. Keep database queries in repositories when using the repository pattern.
4. Validate untrusted input at the application boundary.
5. Use parameterized SQL or safe ORM query APIs.
6. Keep middleware focused on cross-cutting concerns.
7. Register middleware in an intentional order.
8. Centralize unexpected error handling and return safe client messages.
9. Add request IDs and structured logs for observability.
10. Never store request-specific identity data in mutable global variables.
11. Use transactions when a business operation requires multiple database changes to succeed or fail together.
12. Avoid adding layers that do not improve clarity; architecture should fit the size and needs of the application.

---

## 10. Quick Revision

- **Request lifecycle:** The sequence through which a request is received, processed, and answered.
- **Controller / handler:** The HTTP-facing entry point for a route.
- **Deserialization / binding:** Converts incoming serialized data into language-native values.
- **Validation:** Checks that input satisfies expected rules.
- **Transformation:** Converts accepted input into a useful internal representation.
- **Service:** Implements and coordinates business use cases.
- **Repository:** Encapsulates database operations.
- **Middleware:** Runs shared logic in the request-response pipeline.
- **Request context:** Carries request-scoped information such as identity, request ID, deadlines, and cancellation.

### One-line memory trick

```text
Middleware = shared request work
Controller = HTTP coordination
Service    = business decisions
Repository = database operations
Context    = information for this request
```

---

## 11. Backend Interview Questions and Answers

### Q1. What is the request lifecycle in a backend application?

It is the sequence of steps from receiving an HTTP request to sending an HTTP response. It commonly includes middleware, route matching, input parsing and validation, controller execution, service logic, repository/database operations, and response generation.

### Q2. What is the difference between a controller and a service?

A controller handles HTTP-specific concerns such as reading request data and sending a response. A service contains business logic and should not depend on HTTP request or response objects.

### Q3. Why should controllers be thin?

Thin controllers keep HTTP handling separate from business rules. This improves readability, testing, reuse, and maintainability.

### Q4. What is a repository?

A repository is an abstraction around data access. It provides focused methods for reading and writing data without making the service responsible for database query details.

### Q5. Can a service call multiple repositories?

Yes. A service often orchestrates multiple repository operations to complete one business use case.

### Q6. What is middleware?

Middleware is a function that runs during the request-response cycle. It can inspect or modify a request, perform shared work, end the response, or pass control onward.

### Q7. What does `next()` do in Express middleware?

It passes control to the next middleware or route handler. Calling `next(error)` passes an error to Express error-handling middleware.

### Q8. Why does middleware order matter?

Middleware executes in registration order. A handler may depend on earlier middleware—for example, a controller needs the JSON body parser to run before it reads `req.body`.

### Q9. What is error-handling middleware in Express?

It is middleware with the signature `(err, req, res, next)`. It receives errors passed through the Express error flow and sends a consistent response or delegates the error.

### Q10. What is request context?

It is information scoped to a single request and made available to the processing stages for that request. Examples include authenticated user information, a request ID, and cancellation/deadline signals.

### Q11. Why use a request ID?

A request ID helps correlate logs and trace one request across services. It is an observability identifier, not an authentication credential.

### Q12. What is the difference between deserialization and validation?

Deserialization parses data into a usable structure. Validation checks whether that structure follows the application's rules.

### Q13. Should repositories send HTTP responses?

Generally, no. Repositories should focus on data access. HTTP response formatting belongs at the HTTP-facing layer, usually the controller or handler.

### Q14. Should services use `req` and `res`?

Generally, no. Keeping services independent of HTTP makes business logic easier to test and reuse from other entry points.

### Q15. What is the purpose of rate limiting?

It limits request volume over a period to reduce abuse, brute-force attempts, and excessive load.

### Q16. Is CORS an authentication mechanism?

No. CORS is a browser-enforced cross-origin policy. It does not prove a user's identity or replace server-side authorization.

### Q17. Why should sensitive request data not be logged?

Logs may be widely accessible and retained for long periods. Logging passwords, tokens, or personal/payment data can expose users and systems.

### Q18. When should a database transaction be used?

When multiple database operations form one logical operation and must succeed or fail together—for example, creating an order and its order items while updating inventory.

### Q19. Is a request ID the same as a user ID?

No. A request ID identifies one request for tracing. A user ID identifies an account and may appear in many requests.

### Q20. Is this layered architecture mandatory?

No. It is a common way to separate concerns. The number of layers should match the application's complexity and should make the code clearer rather than more complicated.

---

## 12. Study Checklist

- [ ] Explain the backend request lifecycle from memory.
- [ ] Explain the responsibilities of a controller.
- [ ] Identify path, query, body, and header inputs in Express.
- [ ] Explain deserialization, validation, and transformation.
- [ ] Explain why business logic belongs in a service.
- [ ] Explain what a repository does.
- [ ] Write a small controller-service-repository example.
- [ ] Explain how Express middleware and `next()` work.
- [ ] Describe CORS, authentication, rate limiting, logging, compression, and error handling.
- [ ] Explain why middleware registration order matters.
- [ ] Explain request-scoped context and give three use cases.
- [ ] Explain request IDs and how they help distributed tracing.
- [ ] Explain why sensitive data should not be logged.

---

## 13. References

- [Original YouTube video](https://www.youtube.com/watch?v=hyc-7w3pee8)
- [Express.js — Using middleware](https://expressjs.com/en/guide/using-middleware.html)
- [Express.js — Writing middleware](https://expressjs.com/en/guide/writing-middleware.html)
- [Express.js — Error handling](https://expressjs.com/en/guide/error-handling.html)
- [MDN — HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [Go — `context` package](https://pkg.go.dev/context)

---

*These notes are independently written study material based on the supplied video breakdown, with practical Express.js examples and clearly labelled supplementary explanations. Refer to the original video for the creator's full explanation and presentation.*
