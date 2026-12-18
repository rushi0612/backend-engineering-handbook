# Routing in Backend Engineering

> Routing decides which server-side handler should process an incoming request. A route is commonly identified by its HTTP method and URL path.

## Video Reference

- **Video:** https://www.youtube.com/watch?v=SubuU1iOC2s&list=PLui3EUkuMTPgZcV0QhQrOcwMPcBCcd_Q1&index=6
- **Playlist:** https://www.youtube.com/playlist?list=PLui3EUkuMTPgZcV0QhQrOcwMPcBCcd_Q1
- **Topic:** Routing
- **Covered timeline:** 00:35–23:26

> The timestamp order below follows the supplied material. Explanations are expanded in simple language. The final section contains additional practical points that complement the video topics.

---

## 1. What Is Routing?

**Timeline:** [00:35–04:01](https://www.youtube.com/watch?v=SubuU1iOC2s&t=35s)

Routing answers the **“where?”** part of a request. When a browser, mobile app, or another client sends a request to a backend, the server must decide which part of the application should handle it.

The process of matching an incoming request to the correct server-side function or handler is called **routing**.

Think of routing like a delivery address. An address tells a delivery person where a parcel should go. Similarly, a backend uses the request's method and path to decide which handler should receive the request.

### HTTP method + URL path

A route commonly depends on two parts:

1. **HTTP method — What action does the client want?**
2. **URL path — Which resource or location is the action about?**

Example:

```http
GET /users
```

- `GET` is the method. It commonly means the client wants to retrieve information.
- `/users` is the path. It identifies the users resource.

The backend can map this combination to a handler that fetches and returns a list of users.

Now consider:

```http
POST /users
```

The path is still `/users`, but the method is different. This request commonly maps to a handler that creates a new user.

| Request | Typical purpose |
|---|---|
| `GET /users` | Retrieve the users collection |
| `POST /users` | Create a user |
| `GET /users/123` | Retrieve user 123 |
| `PUT /users/123` | Replace/update user 123 |
| `DELETE /users/123` | Delete user 123 |

The method and path together help the server choose the correct handler.

### Request-to-handler flow

```text
Browser / Mobile App
        |
        |  GET /users
        v
    Backend Server
        |
        v
     Route Matching
        |
        | Method = GET
        | Path   = /users
        v
    Users GET Handler
        |
        v
    Fetch users from database
        |
        v
    Build HTTP response
        |
        v
    Browser / Mobile App
```

**Remember:** A route connects a request to server-side logic. The method describes the intended action, the path identifies the resource, and a handler is the function that processes the request.

---

## 2. Static Routes

**Timeline:** [04:35–05:09](https://www.youtube.com/watch?v=SubuU1iOC2s&t=275s)

A **static route** has a fixed URL path. Its path pattern does not contain a variable section.

Example:

```text
/api/books
```

The path remains the same whenever a client requests this endpoint.

The same static path can support different HTTP methods:

```http
GET /api/books
POST /api/books
```

- `GET /api/books`: commonly retrieves the books collection.
- `POST /api/books`: commonly creates a new book.

Compare these paths:

```text
/api/books
/api/books
/api/books
```

The route pattern is fixed.

Now compare:

```text
/api/books/101
/api/books/102
/api/books/103
```

The final segment changes according to the book ID. That is a dynamic route pattern.

| Static route | Common purpose |
|---|---|
| `/api/books` | Work with the books collection |
| `/api/products` | Work with the products collection |
| `/api/categories` | Retrieve or create categories |
| `/api/auth/login` | Handle login requests |
| `/api/auth/logout` | Handle logout requests |

**Important:** Static describes the route pattern, not the response data. `GET /api/books` can return a different list as books are added or removed.

---

## 3. Dynamic Routes and Path Parameters

**Timeline:** [05:23–08:48](https://www.youtube.com/watch?v=SubuU1iOC2s&t=323s)

### What is a dynamic route?

A **dynamic route** contains one or more variable parts in its URL path. These parts allow one route pattern to handle requests for many individual resources.

Example:

```text
/api/users/123
/api/users/456
/api/users/789
```

The IDs change, but the route pattern stays the same:

```text
/api/users/:id
```

Instead of defining a separate route for every user, the backend defines one dynamic route and reads the ID from the request.

### What are path parameters?

A **path parameter** is a variable value included directly in the URL path.

Example:

```text
/api/users/123
```

- `/api/users/` is the fixed part.
- `123` is the path parameter.
- The value identifies a particular user.

Many backend frameworks use a colon (`:`) to mark a dynamic part:

```text
/api/users/:id
```

These requests can match the same route pattern:

```text
/api/users/123
/api/users/456
/api/users/rushi
```

Whether `rushi` is a valid user ID is a separate validation question. The router extracts the value; application logic should validate it.

### Express.js example

```javascript
app.get("/api/users/:id", (req, res) => {
  const userId = req.params.id;

  res.json({
    message: "User details",
    id: userId
  });
});
```

For `GET /api/users/123`, the handler can read `req.params.id`. Its value will be `"123"`.

In Express, route parameter values are normally strings. Convert and validate them if your application expects a number.

**Remember:** Dynamic routes contain variable path segments. Path parameters are part of the URL path and commonly identify a resource. Validate them before using them in database queries or business logic.

---

## 4. Query Parameters

**Timeline:** [09:37–14:46](https://www.youtube.com/watch?v=SubuU1iOC2s&t=577s)

### What are query parameters?

Query parameters are additional key-value pairs sent as part of a URL. They commonly provide options such as search terms, filters, sorting rules, pagination details, and other optional settings.

They begin after a question mark (`?`).

Example:

```text
/api/search?query=some+value
```

- `/api/search` is the path.
- `?` starts the query string.
- `query` is the parameter name.
- `some+value` is its value.

A plus sign in a query string is commonly decoded as a space when form-style URL decoding is used.

### Multiple query parameters

Use an ampersand (`&`) to separate multiple parameters:

```text
/api/products?category=shoes&sort=price
```

- `category=shoes` asks for products in the shoes category.
- `sort=price` asks the server to sort results by price.

Another example:

```text
/api/products?category=shoes&sort=price&order=asc
```

This adds an ascending sort order.

### Why are they useful with GET requests?

GET requests are commonly used to retrieve information. Query parameters provide a convenient way to send search, filter, sort, and pagination options in the URL.

```http
GET /api/books?page=2
```

This can ask the server for the second page of books.

```http
GET /api/books?page=2&limit=10
```

- `page=2`: request the second page.
- `limit=10`: request up to ten books per page.

### Path parameters vs. query parameters

| Path parameter | Query parameter |
|---|---|
| Part of the URL path | Added after `?` |
| Commonly identifies a resource | Commonly controls how results are selected |
| `/users/123` | `/users?role=admin` |
| Often identifies the target resource | Often provides optional search/display criteria |

Think of it this way:

```text
/api/users/123
```

"I want the user whose ID is 123."

```text
/api/users?role=admin
```

"I want users filtered by the admin role."

### Express.js example

```javascript
app.get("/api/books", (req, res) => {
  const page = req.query.page || 1;
  const limit = req.query.limit || 10;

  res.json({ page, limit });
});
```

For `/api/books?page=2&limit=10`, the handler reads the values through `req.query`.

In a real application, validate and convert query values before using them. Reject invalid page numbers and unreasonable page sizes.

**Remember:**
- Query parameters are written after `?`.
- Use `&` to separate multiple parameters.
- They are useful for filtering, sorting, searching, and pagination.
- Avoid putting passwords, access tokens, or other secrets in query strings. URLs may appear in browser history, logs, and analytics systems.

---

## 5. Nested Routes

**Timeline:** [15:09–18:15](https://www.youtube.com/watch?v=SubuU1iOC2s&t=909s)

### What are nested routes?

Nested routes place multiple related resource identifiers within one URL path. They are useful when one resource belongs to or is associated with another resource.

Example:

```text
/api/users/123/posts/456
```

This expresses a relationship between a user and one of that user's posts.

### Break the route into parts

| Part | Type | Meaning |
|---|---|---|
| `/api/users` | Static | Users collection |
| `123` | Dynamic | User ID |
| `/posts` | Static | Posts collection belonging to the user |
| `456` | Dynamic | Specific post ID |

The route can be read as: "Find post 456 belonging to user 123."

### Why use nested routes?

```text
/api/users/123/posts
```

Can represent all posts belonging to user 123.

```text
/api/users/123/posts/456
```

Can represent a particular post belonging to that user.

The URL communicates the relationship and can make the API easier to understand.

### Express.js example

```javascript
app.get("/api/users/:userId/posts/:postId", (req, res) => {
  const { userId, postId } = req.params;

  res.json({ userId, postId });
});
```

For `GET /api/users/123/posts/456`, the handler receives:

```javascript
req.params.userId // "123"
req.params.postId // "456"
```

The application should check that post 456 actually belongs to user 123. Merely receiving both IDs in the URL does not prove that relationship.

### Different levels of information

| Route | Possible meaning |
|---|---|
| `/api/users` | Retrieve the users collection |
| `/api/users/123` | Retrieve a particular user |
| `/api/users/123/posts` | Retrieve posts associated with that user |
| `/api/users/123/posts/456` | Retrieve one post in that user's collection |

### Avoid unnecessary nesting

Nested routes are useful, but extremely long URLs can become difficult to maintain. If a resource has its own independent identity, a direct route may also make sense:

```text
/api/posts/456
```

Choose the structure based on the API's resource model and access rules.

**Remember:** Nested routes express relationships. Static segments identify collections; dynamic segments identify resources. Validate relationships between IDs and avoid nesting without a clear reason.

---

## 6. Route Versioning and Deprecation

**Timeline:** [19:13–21:42](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1153s)

### What is API route versioning?

APIs change over time. A backend team may need to change response structures, field names, data formats, or endpoint behavior.

However, existing frontend applications and third-party clients may still depend on the old API. If the backend changes the API without considering those clients, their applications may stop working. This is called a **breaking change**.

API versioning allows a team to introduce a new API contract while keeping the old one available during a transition period.

### Version numbers in URL paths

A common approach is to include the version in the route:

```text
/api/v1/products
/api/v2/products
```

- `v1` serves clients using the older API contract.
- `v2` can provide the updated API contract.

### Example: Why versioning is needed

Suppose version 1 returns:

```json
{
  "firstName": "Rushi",
  "lastName": "Patil"
}
```

A new version combines the name into one field:

```json
{
  "fullName": "Rushi Patil"
}
```

A frontend that expects `firstName` and `lastName` may fail if the old response is suddenly replaced.

Versioning allows the backend to keep the old response available while clients migrate to the new format.

### Migration window for clients

1. The backend currently supports `/api/v1/products`.
2. The team introduces `/api/v2/products`.
3. Existing clients continue using v1.
4. Frontend developers update their applications to use v2.
5. The team communicates the planned retirement of v1.
6. After an appropriate migration period, v1 can be removed.

### What is deprecation?

**Deprecation** means an API version or endpoint is still available but is planned to be retired. It gives developers time to move to the replacement.

Useful deprecation communication includes:
- Which endpoint or version is deprecated.
- Which version should be used instead.
- When support is expected to end.
- What clients need to change.

### Practical best practices

- Avoid creating a new version for every small, backward-compatible change.
- Introduce a new version when a breaking change requires a different API contract.
- Document differences between versions.
- Give API consumers a reasonable migration period.
- Monitor usage of old versions before removing them.
- Communicate retirement dates clearly.

**Remember:** Versioning helps protect existing clients; deprecation gives them time to migrate.

---

## 7. Catch-All Routes

**Timeline:** [22:18–23:26](https://www.youtube.com/watch?v=SubuU1iOC2s&t=1338s)

### What is a catch-all route?

A **catch-all route** is a fallback route that handles requests that do not match any previously defined route.

Imagine an API supports:

```text
/api/users
/api/products
/api/orders
```

A client requests:

```text
/api/unknown-resource
```

If no specific route matches, the server can send the request to a catch-all handler.

### Wildcard route

A catch-all route is commonly represented by a wildcard pattern, such as:

```text
/*
```

The exact wildcard syntax depends on the backend framework and its version. The purpose is to match otherwise-unhandled paths.

### Why do we need it?

A catch-all handler can return a consistent error response instead of an unclear or framework-default response.

```json
{
  "success": false,
  "message": "Route not found"
}
```

For an unknown API route, the appropriate HTTP status is usually:

```http
404 Not Found
```

### Express.js fallback example

In an Express application, a simple fallback can be placed after the application's defined routes:

```javascript
app.use((req, res) => {
  res.status(404).json({
    success: false,
    message: "Route not found"
  });
});
```

Because this middleware is registered after the application routes, it handles requests that were not handled earlier.

### Route order matters

In many backend frameworks, route registration order affects which handler receives a request.

A broad wildcard or fallback route should generally be registered after specific routes. Otherwise, it may intercept requests intended for another handler.

**Remember:** Catch-all is a fallback mechanism, commonly returns `404 Not Found`, and should be registered after specific application routes. Wildcard syntax varies by framework.

---

## 8. Additional Practical Concepts

> These points extend the supplied video outline with useful routing practices. They are supplementary study material, not additional timestamped sections from the video.

### 8.1 Route matching order and specificity

When multiple routes could match a URL, the framework's matching rules and route registration order matter.

```text
/api/users/me
/api/users/:id
```

The fixed route `/api/users/me` may represent the current user's profile, while `/api/users/:id` represents a user selected by ID.

Define specific routes carefully so a general dynamic route does not accidentally capture a special path. Check the matching behavior of your framework.

### 8.2 A matched route does not guarantee a successful request

Routing only decides which handler should receive a request. The handler still needs to:

1. Validate incoming parameters.
2. Check authentication when required.
3. Check authorization and resource ownership.
4. Execute the required application logic.
5. Handle errors.
6. Return the correct HTTP response.

For example, `/api/users/123` may match a route successfully, but the user record might not exist. The handler may then return `404 Not Found`.

### 8.3 Common routing-related status codes

| Status | Meaning | Example |
|---|---|---|
| `200 OK` | Request succeeded | User details returned |
| `201 Created` | A resource was created | New user created |
| `400 Bad Request` | Request input is invalid | Invalid ID format |
| `401 Unauthorized` | Authentication is missing or invalid | No valid login credentials |
| `403 Forbidden` | Caller is not allowed to perform the action | User lacks permission |
| `404 Not Found` | Resource or route was not found | Unknown user ID or endpoint |
| `405 Method Not Allowed` | Method is not supported for the target resource | POST is not supported on a read-only endpoint |
| `500 Internal Server Error` | Unexpected server-side failure | Unhandled application error |

### 8.4 Routing is not authorization

A route can match successfully even when the caller is not allowed to access the resource.

For example, `GET /api/users/123` may match, but the backend must still decide whether the logged-in user has permission to view user 123.

Route matching and access control are separate responsibilities.

---

## 9. Quick Revision: Route Types

| Route type | Example | Main purpose |
|---|---|---|
| Static | `/api/books` | Fixed path pattern |
| Dynamic | `/api/users/:id` | Handle a variable path value |
| Query parameters | `/api/books?page=2` | Filter, sort, search, or paginate |
| Nested | `/api/users/:userId/posts/:postId` | Express a resource relationship |
| Versioned | `/api/v1/products` | Maintain different API contracts |
| Catch-all | `/*` | Handle otherwise-unmatched paths |

## 10. Key Takeaways

1. Routing maps incoming requests to server-side handlers.
2. The HTTP method describes the action; the path identifies the target resource.
3. Static routes use fixed path patterns.
4. Dynamic routes use path parameters to identify specific resources.
5. Query parameters commonly provide filtering, sorting, searching, and pagination options.
6. Nested routes express relationships between resources.
7. API versioning helps introduce breaking changes without immediately breaking existing clients.
8. Deprecation gives API consumers time to migrate.
9. Catch-all routes provide consistent handling for unknown paths.
10. A matched route must still validate input and enforce authentication and authorization.

## 11. Interview Questions

### Q1. What is routing in backend development?

**Answer:** Routing is the process of matching an incoming HTTP request to the server-side handler responsible for processing it.

### Q2. What two things commonly identify a route?

**Answer:** The HTTP method and the URL path.

### Q3. What is the difference between a static and a dynamic route?

**Answer:** A static route has a fixed path, such as `/api/books`. A dynamic route contains variable path segments, such as `/api/users/:id`.

### Q4. What is a path parameter?

**Answer:** A path parameter is a variable value inside the URL path that commonly identifies a particular resource, such as `123` in `/api/users/123`.

### Q5. What are query parameters used for?

**Answer:** They provide additional request options, commonly for searching, filtering, sorting, and pagination.

### Q6. What is the difference between a path parameter and a query parameter?

**Answer:** A path parameter is part of the URL path and often identifies a resource. A query parameter comes after `?` and commonly controls how results are selected or displayed.

### Q7. What is a nested route?

**Answer:** A nested route includes multiple related resource identifiers in one path, such as `/api/users/123/posts/456`.

### Q8. Why is API versioning useful?

**Answer:** It allows an API to introduce breaking changes in a new version while keeping the old version available for existing clients during migration.

### Q9. What does API deprecation mean?

**Answer:** It means an API endpoint or version is still available but is planned to be retired. Consumers are given time to migrate.

### Q10. What is a catch-all route?

**Answer:** It is a fallback route that handles requests that do not match any defined route, commonly returning a `404 Not Found` response.

### Q11. Does a matched route mean the user is authorized?

**Answer:** No. Route matching and authorization are separate. The backend must still check the caller's permissions.

---

## 12. References

- [Original YouTube video](https://www.youtube.com/watch?v=SubuU1iOC2s&list=PLui3EUkuMTPgZcV0QhQrOcwMPcBCcd_Q1&index=6)
- [Full playlist](https://www.youtube.com/playlist?list=PLui3EUkuMTPgZcV0QhQrOcwMPcBCcd_Q1)
- [Express.js routing documentation](https://expressjs.com/en/guide/routing.html)
- [MDN — URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)

---

## 13. Study Checklist

- [ ] I understand what routing means.
- [ ] I can explain the relationship between an HTTP method and a route path.
- [ ] I can identify static and dynamic routes.
- [ ] I understand path parameters and query parameters.
- [ ] I can explain nested routes.
- [ ] I understand why APIs use versioning and deprecation.
- [ ] I can explain the purpose of a catch-all route.
- [ ] I can create basic routes in Express.js.
