# Complete REST API Design

> **Backend Engineering Study Notes — Video 11**
>
> Focus: REST architecture, URL conventions, HTTP methods, idempotency, API-first workflow, CRUD endpoints, pagination, sorting, filtering, custom actions, responses, and developer experience.

## Source

- **Video:** [Complete REST API Design](https://www.youtube.com/watch?v=RG6q57DwV8Y)
- **Duration covered in the supplied transcript:** Approximately 2 hours 3 minutes
- **Notes based on:** The supplied video summary and transcript.
- **Important:** The notes preserve the video's flow and add clearly labelled clarifications where a statement needs more precise HTTP terminology.

---

# 1. Introduction to API Design

**Video timestamps: 00:00–04:50**

API design is one of the most important responsibilities of a backend engineer. An API is the interface through which another application or client communicates with your backend.

This video focuses on REST APIs. Other API styles and technologies include:

- REST
- RPC (Remote Procedure Call)
- GraphQL

The video focuses on REST because it is widely used and has established conventions.

### Common questions during API design

Backend developers regularly need to decide:

- Should a resource URL use a singular or plural noun?
- Should an update use `PUT` or `PATCH`?
- Which HTTP method should represent a custom action?
- Which status code should be returned?
- What should the request and response JSON look like?
- How should pagination, filtering, and sorting work?
- How can the API be documented consistently?

The purpose of API standards is to reduce guesswork. If developers follow predictable conventions, frontend engineers and external API consumers can understand and integrate APIs more easily.

### Multi-page applications and single-page applications

The video contrasts older multi-page application (MPA) patterns with modern single-page applications (SPA).

**Multi-page application (MPA):**
- Navigation commonly requests a new HTML page from the server.
- The browser loads a new document as the user moves between pages.
- The server often participates directly in page rendering.

**Single-page application (SPA):**
- The browser loads an application shell and JavaScript assets.
- Client-side JavaScript can manage navigation and update the interface without a full page reload.
- The frontend commonly communicates with backend APIs to retrieve and modify data.

This makes a clear API contract especially important: the frontend and backend may be developed and deployed separately.

---

# 2. History of the Web and REST Constraints

**Video timestamps: 04:51–15:00**

## 2.1 Early World Wide Web

The video introduces the early web work associated with **Tim Berners-Lee** and the creation of foundational web technologies.

The concepts discussed include:

1. **URI (Uniform Resource Identifier):** Identifies a resource.
2. **HTTP (Hypertext Transfer Protocol):** Defines communication between clients and servers.
3. **HTML (Hypertext Markup Language):** Describes the structure of web documents.
4. **Web server:** Receives requests and serves resources.
5. **Web browser:** Requests and displays web resources.
6. **WYSIWYG editor:** An editing approach where the displayed result resembles the final output.

These technologies developed over time and remain central to the web.

## 2.2 Why architecture constraints mattered

As the web grew, its architecture needed to support more users, more clients, and more infrastructure. The video introduces Roy Fielding's work on architectural constraints that help the web scale.

REST is defined by a set of architectural constraints. These are more than URL naming conventions.

## 2.3 The six REST constraints

<text weight="semibold">1. Client–Server</text>

The client and server have separate responsibilities.

- Client: user interface and user experience.
- Server: business rules, data access, and application resources.

Benefits:
- Each side can evolve independently.
- Frontend and backend teams can work separately.
- The same backend can serve different kinds of clients.

<text weight="semibold">2. Uniform Interface</text>

Components communicate through a consistent, standardized interface. The video identifies four sub-constraints:

- **Resource identification:** Resources are identified, commonly through URIs.
- **Manipulation through representations:** Clients interact with resources through representations of their state.
- **Self-descriptive messages:** Messages contain enough information to explain how they should be interpreted, such as HTTP methods, headers, and media types.
- **Hypermedia as the Engine of Application State (HATEOAS):** Responses provide links that help clients discover possible next actions.

The key idea is that clients should not need to understand a server's internal implementation to interact with its resources.

<text weight="semibold">3. Layered System</text>

The architecture can contain multiple layers. A component generally interacts with the layer immediately in front of it rather than needing to know every internal component.

Example:

```text
Browser / Mobile App
        |
        v
Load Balancer
        |
        v
API Gateway / Reverse Proxy
        |
        v
Backend Service
        |
        v
Database
```

Layers can support routing, security, caching, load balancing, and scalability.

<text weight="semibold">4. Cache</text>

Responses should explicitly indicate whether they can be cached.

Caching can:
- Reduce repeated work on the server.
- Reduce network traffic.
- Improve response times.
- Help applications scale.

HTTP caching behavior is communicated through headers such as `Cache-Control`, `ETag`, and `Last-Modified`.

<text weight="semibold">5. Stateless</text>

Each request must contain the information needed by the server to understand and process it. The server should not need to remember the conversational context of a previous request in order to interpret the current request.

For example, an authenticated API request may include a valid access token:

```http
GET /v1/projects
Authorization: Bearer <access-token>
```

Why statelessness helps:
- Requests can be handled by different server instances.
- Horizontal scaling is easier.
- A load balancer can distribute requests among multiple instances.
- Server-side session affinity is not required for the REST interaction itself.

**Clarification:** Stateless REST does not mean a server stores no data. The server can store users, orders, projects, and other application resources. The constraint concerns client interaction state between requests.

<text weight="semibold">6. Code on Demand (Optional)</text>

A server can extend client functionality by sending executable code, such as JavaScript, for the client to run.

This constraint is optional in REST.

## 2.4 REST and Roy Fielding

The video explains that Roy Fielding described and named REST (Representational State Transfer) in his 2000 doctoral dissertation.

REST is an architectural style based on constraints. An API that uses HTTP and JSON is not automatically fully RESTful; REST has broader architectural requirements.

---

# 3. Understanding the Name REST

**Video timestamps: 15:00–21:50**

REST stands for **Representational State Transfer**.

## 3.1 Representational

A resource can be represented in different formats depending on the client and the use case.

Common representation formats include:
- JSON
- XML
- HTML

Example: A user resource may be represented as JSON for an API client:

```json
{
  "id": "usr_101",
  "name": "Asha",
  "createdAt": "2026-12-14T10:00:00Z"
}
```

A browser-facing server could represent related information as an HTML document.

The underlying resource is the same, but its representation can differ.

## 3.2 State

State means the current condition or attributes of a resource.

Example: An e-commerce shopping cart may have:
- Items
- Quantities
- Item prices
- Total price

A representation of the cart communicates information about its current state.

## 3.3 Transfer

Transfer means moving a resource representation between client and server.

HTTP provides the communication protocol and methods used for this exchange.

```text
Client
  |
  | HTTP request
  | GET /v1/books/101
  v
Server
  |
  | Finds the resource
  | Creates a representation
  v
HTTP response
  |
  | JSON representation
  v
Client
```

### Put the three words together

- **Representation:** The format in which resource information is expressed.
- **State:** The current data or condition of the resource.
- **Transfer:** Moving that representation between client and server.

---

# 4. URL Structure and API Route Conventions

**Video timestamps: 21:53–30:52**

A URL has multiple components.

Example:

```text
https://api.example.com/v1/books/123?limit=10#details
```

| Component | Example | Purpose |
|---|---|---|
| Scheme | `https` | Protocol used to access the resource |
| Authority / host | `api.example.com` | Server host, optionally including a port |
| Version segment | `v1` | API version convention |
| Path | `/books/123` | Identifies the resource or route |
| Query string | `?limit=10` | Supplies additional parameters |
| Fragment | `#details` | Identifies a location within a document |

**Important:** The fragment is handled by the client/browser and is not sent as part of the HTTP request to the server.

## 4.1 API subdomain

A common convention is to use an API subdomain:

```text
https://api.example.com
```

This is a convention, not a requirement. APIs can also live under a path on the main domain.

## 4.2 API versioning

A common path-based versioning pattern is:

```text
https://api.example.com/v1/books
```

A later incompatible version might use:

```text
https://api.example.com/v2/books
```

Versioning helps API providers evolve contracts while giving clients time to migrate.

The video recommends including versioning as a design convention. In practice, versioning strategy depends on the API and its compatibility policy; not every API must use a version segment from its first endpoint.

## 4.3 Use plural nouns for resource collections

The video's convention is to use plural nouns for resource path segments.

Preferred:

```http
GET /v1/books
```

Avoid mixing singular and plural styles:

```http
GET /v1/book
GET /v1/books
```

Even when fetching one book, keep the collection name plural:

```http
GET /v1/books/123
```

Here:
- `books` identifies the collection/resource type.
- `123` identifies one member of that collection.

## 4.4 Use path hierarchy to express relationships

A forward slash separates path segments and can express a hierarchy.

Example:

```http
GET /v1/organizations/10/projects
GET /v1/organizations/10/projects/25
```

This communicates that projects are being accessed in the context of organization `10`.

Use nested paths when the parent-child relationship is meaningful and useful to the API consumer. Do not create unnecessarily deep URLs.

## 4.5 URL readability and slugs

The video recommends:
- Avoid spaces in URL paths.
- Avoid underscores for human-readable slugs.
- Use lowercase.
- Replace spaces in slugs with hyphens.

Example title:

```text
Harry Potter
```

Example slug:

```text
harry-potter
```

Example route:

```http
GET /v1/books/harry-potter
```

A slug is a readable identifier derived from a resource property. It should be handled consistently, and the server should still validate and resolve it safely.

---

# 5. HTTP Methods and Idempotency

**Video timestamps: 31:00–46:30**

## 5.1 What is idempotency?

An operation is **idempotent** when repeating the same request has the same intended effect on server state as performing it once.

Example:

```http
PATCH /v1/users/123
Content-Type: application/json

{
  "name": "Asha"
}
```

If repeating this request leaves the user's name as `Asha`, the operation is idempotent for that particular implementation.

Idempotency is about the intended effect on server state, not necessarily identical response bodies or status codes.

## 5.2 Main HTTP methods

| Method | Common purpose | Idempotent by HTTP semantics? |
|---|---|---|
| `GET` | Retrieve a resource | Yes |
| `POST` | Create a resource or perform an action | No, generally |
| `PUT` | Create/replace the target resource representation | Yes |
| `PATCH` | Apply partial modifications | Not guaranteed |
| `DELETE` | Delete the target resource | Yes |

The video focuses on GET, POST, PUT, PATCH, and DELETE. It also mentions HEAD and OPTIONS.

### GET — Read data

Example:

```http
GET /v1/books
```

GET retrieves data and should not cause a state-changing side effect.

Calling GET multiple times should not create or modify resources.

**Clarification:** The returned data may differ over time because other users or processes can change the database. Idempotency concerns the effect of the GET request itself, not whether the response is always byte-for-byte identical.

### POST — Create or perform an action

Create example:

```http
POST /v1/books
Content-Type: application/json

{
  "name": "The Example Book",
  "description": "A sample book"
}
```

A successful creation commonly returns `201 Created`.

If the same POST is sent repeatedly, it may create multiple resources. That is why POST is generally non-idempotent.

POST can also represent custom actions that do not fit naturally into ordinary CRUD operations, such as sending an email or cloning a project.

### PUT — Replace a resource

Example:

```http
PUT /v1/users/123
Content-Type: application/json

{
  "name": "Asha",
  "email": "asha@example.com"
}
```

PUT generally means replacing the target resource's representation with the supplied representation. Repeating the same PUT should leave the target in the same intended state.

Be clear about which fields are required and how omitted fields are handled in your API contract.

### PATCH — Partially update a resource

Example:

```http
PATCH /v1/users/123
Content-Type: application/json

{
  "name": "Asha"
}
```

PATCH is used to apply a partial modification. The client does not necessarily need to send every field.

**Important correction to the simplified video summary:** PATCH is not automatically idempotent according to HTTP semantics. A PATCH operation can be designed to be idempotent (for example, setting `name` to a fixed value), but other PATCH operations may not be (for example, incrementing a counter).

### DELETE — Remove a resource

Example:

```http
DELETE /v1/books/123
```

DELETE is idempotent in terms of intended server state. The first request may remove the resource; a repeated request should not remove anything further.

A server might return `204 No Content` after the first request and `404 Not Found` on a later request. Different response codes do not automatically mean the method is non-idempotent; the important question is whether repeating the operation creates additional state changes.

## 5.3 Safe methods vs idempotent methods

- **Safe:** The method is intended to be read-only from the client's perspective. GET is safe.
- **Idempotent:** Repeating the request has the same intended server-state effect. GET, PUT, and DELETE are idempotent; PATCH may or may not be.

GET is both safe and idempotent. PUT and DELETE are idempotent but are not safe.

## 5.4 Custom actions and POST

Some business operations are not simple create, read, update, or delete operations.

Examples:
- Send an email.
- Archive an organization.
- Clone a project.
- Trigger an approval workflow.

The video uses POST for such custom actions.

Example:

```http
POST /v1/organizations/10/archive
```

Or:

```http
POST /v1/projects/25/clone
```

A custom action may return:
- `200 OK` when it completes and returns a result.
- `201 Created` if it creates a new resource.
- Another appropriate status code based on the outcome.

Do not assume every POST returns `201 Created`.

---

# 6. API Design Workflow: Design Before Coding

**Video timestamps: 46:30–52:13**

The video emphasizes designing the API interface before implementing business logic.

A good API should be:
- Intuitive.
- Predictable.
- Consistent.
- Clearly documented.
- Easy for another developer to integrate.

Following conventions reduces guesswork and integration mistakes.

## 6.1 Start with UI designs and requirements

Start by understanding:
- Figma designs or wireframes.
- User stories.
- Product requirements.
- Client requirements.
- How users interact with the product.

The UI helps reveal what data the application needs and what operations users must perform.

## 6.2 Identify resources from requirements

The video gives a useful beginner-friendly rule:

> Look for important nouns in the requirements and UI. These often point to the resources your backend needs.

Example: A project-management platform may contain:

- Organizations
- Users
- Projects
- Tasks
- Tags

These are candidate resources. They must still be checked against actual business requirements and relationships.

## 6.3 Design the database schema

After identifying resources, design how the data will be stored.

The video uses a simplified example with:

```text
organizations
     |
     +---- projects
                |
                +---- tasks
```

This is a conceptual relationship:
- An organization can have multiple projects.
- A project can have multiple tasks.

Database design is a separate engineering activity, but it informs the API design.

## 6.4 Identify operations for each resource

For each resource, list the operations the client needs.

Typical CRUD operations:

- Create
- Read a list
- Read one item
- Update
- Delete

Then identify any custom actions, such as archive or clone.

## 6.5 Design the interface using an API client

The video demonstrates **Insomnia**, and mentions Postman as an alternative.

These tools can help define and test:
- HTTP method.
- URL.
- Path parameters.
- Query parameters.
- Request headers.
- Request body.
- Expected response.
- Status codes.

The purpose at this stage is to design the contract, not to implement the backend.

---

# 7. Resource and Schema Design Example

**Video timestamps: 52:13–59:08**

The example platform is a project-management SaaS application.

### Candidate resources

| Resource | Meaning |
|---|---|
| Organizations | Companies or teams using the platform |
| Projects | Workspaces/projects within an organization |
| Tasks | Work items within a project |

A simplified relational view:

```text
Organization
    |
    | one-to-many
    v
Projects
    |
    | one-to-many
    v
Tasks
```

After the resource list and database relationships are understood, define the endpoints the client needs.

### API design checklist for each resource

For every resource, ask:

1. Can the client create it?
2. Can the client list all or some of them?
3. Can the client retrieve one by ID?
4. Can the client partially update it?
5. Can the client replace it?
6. Can the client delete it?
7. Does it need custom actions?
8. Does the list endpoint need pagination, sorting, or filtering?

---

# 8. CRUD API Endpoint Design

**Video timestamps: 59:08–1:05:20 and 1:23:00–1:33:24**

The video demonstrates organization endpoints and then repeats the same design patterns for projects.

## 8.1 Organization endpoints

A typical endpoint set:

| Operation | Method | Route | Purpose |
|---|---|---|---|
| List organizations | GET | `/v1/organizations` | Retrieve a list |
| Create organization | POST | `/v1/organizations` | Create a new organization |
| Get one organization | GET | `/v1/organizations/{organizationId}` | Retrieve one organization |
| Update organization | PATCH | `/v1/organizations/{organizationId}` | Partially update it |
| Delete organization | DELETE | `/v1/organizations/{organizationId}` | Delete it |

Notice that create and list use the same path but different HTTP methods. The method and path together identify the operation.

## 8.2 Create resource: POST

Example:

```http
POST /v1/organizations
Content-Type: application/json
```

Request body:

```json
{
  "name": "Damoti Infotech",
  "description": "Software development company"
}
```

A successful create commonly returns:

```http
201 Created
```

Example response:

```json
{
  "data": {
    "id": "org_101",
    "name": "Damoti Infotech",
    "description": "Software development company",
    "status": "active",
    "createdAt": "2026-12-14T10:00:00Z"
  }
}
```

The server should generate or control fields such as IDs and timestamps. Do not blindly accept server-managed fields from the client.

## 8.3 List resources: GET

```http
GET /v1/organizations
```

The list response can contain an array of resources and pagination metadata.

## 8.4 Get one resource: GET with path parameter

```http
GET /v1/organizations/org_101
```

The ID identifies the specific resource.

## 8.5 Update resource: PATCH

```http
PATCH /v1/organizations/org_101
Content-Type: application/json
```

```json
{
  "description": "Updated company description"
}
```

Only the supplied field is being changed in this example.

## 8.6 Delete resource: DELETE

```http
DELETE /v1/organizations/org_101
```

The video demonstrates `204 No Content` for a successful delete. A `204` response has no response body.

## 8.7 Project endpoints

The same conventions apply to projects:

| Operation | Method | Route |
|---|---|---|
| List projects | GET | `/v1/projects` |
| Create project | POST | `/v1/projects` |
| Get one project | GET | `/v1/projects/{projectId}` |
| Update project | PATCH | `/v1/projects/{projectId}` |
| Delete project | DELETE | `/v1/projects/{projectId}` |
| Clone project | POST | `/v1/projects/{projectId}/clone` |

Example create project body:

```json
{
  "name": "Website Redesign",
  "organizationId": "org_101",
  "status": "planned",
  "description": "Redesign the company website"
}
```

The video emphasizes that IDs and timestamps are server-managed fields, rather than values the client should provide when creating a project.

---

# 9. Success and Error Response Design

**Video timestamps: approximately 1:04:40–1:05:20 and 1:28:50–1:33:24**

An API should return meaningful HTTP status codes and predictable response structures.

## 9.1 Common success codes

| Status | When to use | Example |
|---|---|---|
| `200 OK` | Request succeeded and response has content | GET, successful update, action result |
| `201 Created` | A new resource was created | POST create |
| `204 No Content` | Request succeeded and there is no response body | Successful DELETE |

A custom POST action may return `200` if it performs an operation without creating a new resource. If it creates a resource, `201` may be appropriate.

## 9.2 Not found: single resource vs list

The video highlights an important distinction.

**Single resource request:**

```http
GET /v1/organizations/org_missing
```

If that organization does not exist, return:

```http
404 Not Found
```

**List request:**

```http
GET /v1/organizations?status=unknown
```

If no organizations match the filter, return a successful list response with an empty array:

```json
{
  "data": [],
  "total": 0,
  "page": 1,
  "totalPages": 0
}
```

The list endpoint itself exists and the query was processed successfully. No matching records is not the same as a missing endpoint or a missing single resource.

## 9.3 Example consistent error body

The transcript emphasizes meaningful error status codes and error behavior. A useful consistent format is:

```json
{
  "error": {
    "code": "ORGANIZATION_NOT_FOUND",
    "message": "The requested organization was not found"
  }
}
```

This is an illustrative response structure, not a fixed schema prescribed by the video.

---

# 10. Pagination

**Video timestamps: 1:05:20–1:15:57**

Pagination divides a large result set into smaller portions.

Without pagination, a list endpoint might try to return thousands of records in one response. This can:
- Increase database and server work.
- Increase JSON serialization and transfer costs.
- Increase response time.
- Consume more memory and bandwidth.
- Make the frontend slower.
- Send more data than the user currently needs.

## 10.1 Page and limit

The video uses two query parameters:

- `page`: Which portion of the list the client wants.
- `limit`: How many records should be returned per page.

Example:

```http
GET /v1/organizations?page=1&limit=2
```

Assume the database has five organizations sorted newest first:

```text
All records: Org 5, Org 4, Org 3, Org 2, Org 1

page=1, limit=2  -> Org 5, Org 4
page=2, limit=2  -> Org 3, Org 2
page=3, limit=2  -> Org 1
```

## 10.2 Pagination response metadata

The video demonstrates these fields:

- `data`: Records for the requested page.
- `total`: Total number of matching records.
- `page`: Current page number.
- `totalPages`: Total number of pages.

Example:

```json
{
  "data": [
    {
      "id": "org_105",
      "name": "Organization 5"
    },
    {
      "id": "org_104",
      "name": "Organization 4"
    }
  ],
  "total": 5,
  "page": 1,
  "limit": 2,
  "totalPages": 3
}
```

The `limit` field is included here as useful supplementary metadata; the video's core response fields are data, total, page, and totalPages.

## 10.3 Calculate total pages

A common formula is:

\[
\text{totalPages} = \left\lceil \frac{\text{total}}{\text{limit}} \right\rceil
\]

Example:

\[
\left\lceil \frac{5}{2} \right\rceil = 3
\]

If there are no matching records, a common convention is `totalPages: 0`.

## 10.4 Sane pagination defaults

The server should provide defaults if the client omits pagination parameters.

Example:
- Default page: `1`
- Default limit: `10` or `20`
- Maximum limit: a configured safe value, such as `100`

Do not allow unlimited or extremely large limits without a deliberate reason.

## 10.5 Offset pagination

A common implementation uses an offset:

\[
\text{offset} = (\text{page} - 1) \times \text{limit}
\]

For example, page 3 with limit 10:

\[
(3 - 1) \times 10 = 20
\]

The database query skips 20 rows and returns the next 10.

**Supplementary note:** Offset pagination is simple, but for very large or frequently changing datasets, cursor/keyset pagination may provide more stable and efficient navigation.

---

# 11. Sorting

**Video timestamps: 1:16:06–1:21:19**

Sorting lets the client choose the order of records in a list.

The video demonstrates two query parameters:

- `sortBy`: Which field should be used for sorting.
- `sortOrder`: Direction of sorting.

Example:

```http
GET /v1/organizations?sortBy=name&sortOrder=asc
```

Possible values:
- `asc`: Ascending.
- `desc`: Descending.

Example:

```text
Ascending by name:
Organization 1
Organization 2
Organization 3

Descending by name:
Organization 3
Organization 2
Organization 1
```

## 11.1 Default sorting

The server should choose a predictable default sort order even when the client does not specify one.

The video suggests:
- Default sort field: `createdAt`
- Default sort order: `desc`

This usually places the newest records first.

Example:

```http
GET /v1/organizations
```

The server can behave as though the client requested:

```http
GET /v1/organizations?sortBy=createdAt&sortOrder=desc
```

## 11.2 Validate sorting fields

**Supplementary engineering guidance:** Never insert arbitrary client-provided field names directly into SQL.

Use an allowlist:

```js
const allowedSortFields = [
  "name",
  "status",
  "createdAt",
];

const sortBy = allowedSortFields.includes(req.query.sortBy)
  ? req.query.sortBy
  : "createdAt";
```

The database column mapping should be controlled by the server.

---

# 12. Filtering

**Video timestamps: 1:21:19–1:23:24**

Filtering allows the client to request only records matching specific conditions.

Example:

```http
GET /v1/organizations?status=active
```

This returns only organizations whose status is `active`.

Another example:

```http
GET /v1/projects?organizationId=org_101
```

This returns projects associated with a particular organization, if the API supports that filter.

Filtering can be combined with pagination and sorting:

```http
GET /v1/organizations?status=active&page=1&limit=10&sortBy=createdAt&sortOrder=desc
```

The server should validate filter fields and values. Unsupported filter parameters should be handled consistently and documented.

---

# 13. Custom Actions

**Video timestamps: 1:33:24–1:40:23 and 1:52:15–1:55:49**

A custom action is a business operation that does not fit naturally into basic CRUD behavior.

## 13.1 Archive an organization

At first glance, archiving an organization may look like a simple update:

```json
{
  "status": "archived"
}
```

But the business operation might also require:
- Archiving or handling associated projects.
- Updating related tasks.
- Notifying organization members.
- Sending emails.
- Triggering audit or workflow events.

The operation is more than changing one field. The video models it as a custom action:

```http
POST /v1/organizations/org_101/archive
```

The server performs the complete archive workflow.

The video demonstrates a `200 OK` response because the action changes the organization's state but does not create a new resource.

## 13.2 Clone a project

Cloning a project may involve:
- Creating a new project with a new ID.
- Copying project fields.
- Copying tasks or related records.
- Performing additional server-side operations.

Example:

```http
POST /v1/projects/project_101/clone
```

If the clone operation creates a new project, the server may return:

```http
201 Created
```

with the newly created project representation.

## 13.3 General custom-action pattern

```http
POST /v1/{resources}/{resourceId}/{action}
```

Examples:

```http
POST /v1/organizations/org_101/archive
POST /v1/projects/project_101/clone
POST /v1/invoices/invoice_101/approve
POST /v1/orders/order_101/cancel
```

Use custom actions when the endpoint represents a meaningful business command or workflow, not merely to avoid designing ordinary resource operations.

---

# 14. Consistent API Design Across Resources

**Video timestamps: 1:40:23–1:56:30**

The video repeats the same endpoint design approach for organizations and projects to demonstrate consistency.

Consistency should apply to:

- Resource naming.
- Plural path segments.
- HTTP method semantics.
- Dynamic parameter naming.
- JSON field naming.
- Request body structures.
- Response structures.
- Pagination parameters.
- Sorting and filtering conventions.
- Error formats.

## 14.1 Use camelCase JSON fields

The video recommends camelCase for JSON payload fields.

Example:

```json
{
  "name": "Website Redesign",
  "organizationId": "org_101",
  "createdAt": "2026-12-14T10:00:00Z"
}
```

Avoid mixing styles:

```json
{
  "organization_id": "org_101",
  "createdAt": "2026-12-14T10:00:00Z",
  "DESC": "Example"
}
```

Choose one naming convention and use it throughout the API.

## 14.2 Keep field names consistent

If one resource uses `description`, another resource with the same concept should not unexpectedly use `desc`, `detailsText`, or `dsc`.

Consistent naming reduces frontend integration effort and prevents avoidable errors.

## 14.3 Keep server-managed fields under server control

Common server-managed fields include:
- `id`
- `createdAt`
- `updatedAt`

The client generally should not choose these values when creating a resource.

---

# 15. Developer Experience and API Best Practices

**Video timestamps: 1:56:30–2:03:26**

The video closes with recommendations for making APIs easy to use and maintain.

## 15.1 Interactive API documentation

Use **OpenAPI** documentation and tools such as Swagger UI to document and test APIs.

Documentation can describe:
- Available endpoints.
- HTTP methods.
- Path and query parameters.
- Request body schemas.
- Response schemas.
- Status codes.
- Authentication requirements.
- Example requests and responses.

An interactive playground lets developers try endpoints without having to read or inspect the backend source code.

## 15.2 Consistency

Keep routes, JSON payloads, query parameters, and responses consistent across resources.

Once a naming and response pattern is selected, avoid arbitrary changes between endpoints.

## 15.3 Sane defaults

Provide sensible defaults so clients do not need to send every optional parameter.

Examples:

| Parameter or field | Example default |
|---|---|
| `page` | `1` |
| `limit` | `10` or `20` |
| `sortBy` | `createdAt` |
| `sortOrder` | `desc` |
| New organization `status` | `active` |

Defaults should match the business requirements and be documented.

For create operations, require only the information genuinely needed from the client. Optional fields can receive safe server-side defaults.

## 15.4 Avoid cryptic abbreviations

Prefer:

```json
{
  "description": "A project description"
}
```

Avoid:

```json
{
  "dsc": "A project description"
}
```

Readable names make APIs easier to understand, especially for developers who did not design them.

## 15.5 Design first, implement second

The video strongly recommends a separate API design stage before coding.

A practical sequence:

```text
Understand requirements and UI
          |
          v
Identify resources
          |
          v
Design database schema
          |
          v
List CRUD operations and custom actions
          |
          v
Design routes, methods, and payloads
          |
          v
Define status codes and response formats
          |
          v
Plan pagination, sorting, and filtering
          |
          v
Document with OpenAPI / Swagger
          |
          v
Implement backend logic
          |
          v
Test and maintain the API contract
```

---

# 16. Complete REST API Design Example

This section combines the video's project-management example into one reference.

## 16.1 Resource endpoints

| Resource | Operation | Method | Endpoint |
|---|---|---|---|
| Organizations | List | GET | `/v1/organizations` |
| Organizations | Create | POST | `/v1/organizations` |
| Organizations | Get one | GET | `/v1/organizations/{organizationId}` |
| Organizations | Partial update | PATCH | `/v1/organizations/{organizationId}` |
| Organizations | Delete | DELETE | `/v1/organizations/{organizationId}` |
| Organizations | Archive | POST | `/v1/organizations/{organizationId}/archive` |
| Projects | List | GET | `/v1/projects` |
| Projects | Create | POST | `/v1/projects` |
| Projects | Get one | GET | `/v1/projects/{projectId}` |
| Projects | Partial update | PATCH | `/v1/projects/{projectId}` |
| Projects | Delete | DELETE | `/v1/projects/{projectId}` |
| Projects | Clone | POST | `/v1/projects/{projectId}/clone` |
| Tasks | List | GET | `/v1/tasks` |
| Tasks | Create | POST | `/v1/tasks` |
| Tasks | Get one | GET | `/v1/tasks/{taskId}` |
| Tasks | Partial update | PATCH | `/v1/tasks/{taskId}` |
| Tasks | Delete | DELETE | `/v1/tasks/{taskId}` |

The task endpoints are an application of the same pattern to the task resource; the video describes repeating the established pattern for tasks.

## 16.2 Example list endpoint

```http
GET /v1/organizations?status=active&page=1&limit=10&sortBy=createdAt&sortOrder=desc
```

This request asks for:
- Active organizations only.
- First page.
- Ten records per page.
- Newest organizations first.

## 16.3 Example list response

```json
{
  "data": [
    {
      "id": "org_101",
      "name": "Damoti Infotech",
      "status": "active",
      "createdAt": "2026-12-14T10:00:00Z"
    }
  ],
  "total": 1,
  "page": 1,
  "limit": 10,
  "totalPages": 1
}
```

## 16.4 Example create endpoint

```http
POST /v1/projects
Content-Type: application/json
```

```json
{
  "name": "Website Redesign",
  "organizationId": "org_101",
  "status": "planned",
  "description": "Redesign the public website"
}
```

Possible success response:

```http
201 Created
```

```json
{
  "data": {
    "id": "project_201",
    "name": "Website Redesign",
    "organizationId": "org_101",
    "status": "planned",
    "description": "Redesign the public website",
    "createdAt": "2026-12-14T10:00:00Z"
  }
}
```

## 16.5 Example partial update

```http
PATCH /v1/projects/project_201
Content-Type: application/json
```

```json
{
  "description": "Updated project description"
}
```

## 16.6 Example custom action

```http
POST /v1/projects/project_201/clone
```

Possible response:

```http
201 Created
```

The response should describe the newly created project.

---

# 17. Important Clarifications and Engineering Notes

These points make the video concepts more precise for real backend development.

1. **REST is an architectural style, not just CRUD over HTTP.** A JSON API with plural routes can follow useful REST conventions without necessarily satisfying every REST constraint.
2. **PATCH is not guaranteed to be idempotent.** Design its behavior deliberately and document it.
3. **Idempotency is about intended server-state effects.** Repeated DELETE requests can return different status codes and still be idempotent.
4. **A GET response can change over time.** Another user may modify data; GET remains safe because the request itself should not change server state.
5. **URL fragments are not sent to the server.** They are primarily used by the client/browser.
6. **API versioning is a strategy, not a universal law.** Use a clear compatibility and deprecation policy.
7. **Plural nouns and camelCase are conventions.** Consistency is more important than claiming one naming style is mandated by REST.
8. **Validate pagination and sorting inputs.** Set a maximum limit and allowlist sortable fields.
9. **Do not confuse empty collections with missing individual resources.** An empty filtered list normally returns `200` with an empty array; a missing requested item commonly returns `404`.
10. **Use POST for custom actions carefully.** The action should represent a meaningful command or workflow.
11. **Protect server-managed fields.** Do not allow clients to set IDs, timestamps, or privileged fields without explicit requirements and authorization.
12. **Document behavior, not only routes.** Include authentication, validation rules, response examples, and error cases.

---

# 18. Quick Revision

| Concept | Remember |
|---|---|
| REST | Representational State Transfer |
| Client–Server | Separates user interface from server responsibilities |
| Uniform Interface | Consistent way to identify and interact with resources |
| Layered System | Architecture can contain intermediary layers |
| Cache | Responses declare caching behavior |
| Stateless | Each request carries the context needed to process it |
| Code on Demand | Optional transfer of executable code |
| Resource | A meaningful entity exposed by the API |
| URI/URL | Identifier/address used to locate a resource |
| Path parameter | Identifies a particular resource |
| Query parameter | Controls filtering, sorting, pagination, etc. |
| GET | Retrieve |
| POST | Create or execute a command/action |
| PUT | Replace |
| PATCH | Partially modify |
| DELETE | Remove |
| Idempotency | Repeating a request has the same intended state effect |
| Pagination | Return a portion of a large list |
| Filtering | Return records matching conditions |
| Sorting | Return records in a chosen order |
| OpenAPI | Standard format for describing HTTP APIs |
| Swagger UI | Interactive interface for exploring an OpenAPI description |

### One-line memory guide

```text
REST        = architectural constraints
Resources   = nouns
Routes      = resource paths
Methods     = operation semantics
Query       = filtering, sorting, pagination
Responses   = status + predictable data
Docs        = OpenAPI / Swagger
Consistency = less guesswork for API consumers
```

---

# 19. Backend Interview Questions and Answers

### Q1. What is REST?

REST stands for Representational State Transfer. It is an architectural style for distributed systems that uses constraints such as client-server separation, statelessness, caching, a uniform interface, and a layered system.

### Q2. Is every JSON API a REST API?

No. Using JSON and HTTP does not automatically make an API RESTful. REST is defined by architectural constraints, not just a particular data format or URL style.

### Q3. What are the six REST constraints?

Client-server, uniform interface, layered system, cache, statelessness, and optional code on demand.

### Q4. What is statelessness?

Each request contains the information required to process it. The server does not rely on remembering client interaction context from a previous request.

### Q5. Does stateless mean the server cannot store data?

No. The server can store application data such as users and orders. Statelessness concerns the client interaction context between requests.

### Q6. What is a resource in REST?

A resource is an identifiable concept or entity exposed through the API, such as a user, organization, project, or task.

### Q7. Why use plural resource names?

Plural names represent the collection consistently. For example, `/books` represents the books collection, while `/books/123` identifies one book.

### Q8. What is the difference between path and query parameters?

Path parameters identify a resource, such as `/books/123`. Query parameters modify or control a request, such as `/books?page=2&limit=10`.

### Q9. What is idempotency?

An operation is idempotent when repeating the same request has the same intended effect on server state as performing it once.

### Q10. Which common HTTP methods are idempotent?

GET, PUT, and DELETE are idempotent. PATCH may be idempotent depending on its implementation. POST is generally non-idempotent.

### Q11. What is the difference between PUT and PATCH?

PUT generally replaces the target resource representation. PATCH applies a partial modification.

### Q12. Is PATCH always idempotent?

No. A PATCH that sets a field to a fixed value can be idempotent. A PATCH that increments a value may not be.

### Q13. Why is POST generally non-idempotent?

Repeated POST requests may create multiple resources or perform an action multiple times.

### Q14. Why can DELETE return 404 on a repeated request and still be idempotent?

The first request removes the resource. A later request may report that it is already missing. The later request does not cause an additional state change.

### Q15. What is API versioning?

API versioning allows an API to evolve while managing compatibility for existing clients. A path-based example is `/v1/books`.

### Q16. What is pagination?

Pagination divides a large list into smaller portions so the server does not need to return every record in one response.

### Q17. What is the purpose of `page` and `limit`?

`page` selects the portion of data, while `limit` controls the maximum number of records in that portion.

### Q18. What is the purpose of `totalPages`?

It tells the client how many pages exist, helping it decide whether another page can be requested.

### Q19. What is filtering?

Filtering limits results to records that match a condition, such as `/organizations?status=active`.

### Q20. What is sorting?

Sorting controls the order of returned records, such as `/organizations?sortBy=createdAt&sortOrder=desc`.

### Q21. Why should list endpoints have default sorting?

A predictable default order makes results stable and easier for clients to understand. The video suggests newest-first sorting by `createdAt`.

### Q22. When should an API return 404?

Commonly when a client requests a specific resource that does not exist, such as `/organizations/org_missing`.

### Q23. Should an empty list return 404?

Usually no. A valid list request with no matching records should return `200 OK` with an empty array and appropriate metadata.

### Q24. What is a custom action endpoint?

It represents a business command that is not ordinary CRUD, such as archiving an organization or cloning a project.

### Q25. Why use Swagger or OpenAPI?

OpenAPI documents the API contract, while tools such as Swagger UI can provide an interactive way to explore and test endpoints.

### Q26. Why should API payloads be consistent?

Consistent field names and structures reduce client-side guesswork, integration errors, and maintenance effort.

### Q27. Why use sane defaults?

Defaults let clients omit obvious optional values and make common API calls simpler and more predictable.

### Q28. Why avoid abbreviations in API fields?

Clear names such as `description` are easier for other developers to understand than unclear abbreviations such as `dsc`.

### Q29. What should a backend engineer do before implementing an API?

Understand the requirements and UI, identify resources, consider the data model, list client operations, design routes and payloads, define responses, and document the contract.

### Q30. What is the difference between API design and API implementation?

API design defines the contract—routes, methods, parameters, payloads, status codes, and responses. Implementation writes the server code that fulfils that contract.

---

# 20. Study Checklist

- [ ] Explain REST in your own words.
- [ ] Name and explain the six REST constraints.
- [ ] Explain the difference between a resource and its representation.
- [ ] Identify scheme, host, path, query, and fragment in a URL.
- [ ] Explain why the fragment is not sent in the HTTP request.
- [ ] Design plural resource routes.
- [ ] Explain GET, POST, PUT, PATCH, and DELETE.
- [ ] Explain safe methods and idempotency.
- [ ] Explain why PATCH is not always idempotent.
- [ ] Design CRUD endpoints for organizations, projects, and tasks.
- [ ] Design a custom action such as archive or clone.
- [ ] Explain 200, 201, 204, and 404 responses.
- [ ] Explain why an empty list normally returns 200 with an empty array.
- [ ] Design a paginated response with data, total, page, and totalPages.
- [ ] Explain page and limit.
- [ ] Design sorting and filtering query parameters.
- [ ] Explain why sort fields need validation.
- [ ] Explain the API-first design workflow.
- [ ] Explain the role of OpenAPI and Swagger UI.
- [ ] Explain why consistency and sensible defaults matter.

---

# 21. References

- [Original video — Complete REST API Design](https://www.youtube.com/watch?v=RG6q57DwV8Y)
- [Roy Fielding — Architectural Styles and the Design of Network-based Software Architectures](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 5789 — PATCH Method for HTTP](https://www.rfc-editor.org/rfc/rfc5789)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [Swagger](https://swagger.io/)
- [MDN — HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- [MDN — URL](https://developer.mozilla.org/en-US/docs/Web/API/URL)

---

*These are independently written study notes based on the supplied video summary and transcript. The practical examples and clarification section are supplementary learning material; refer to the original video for the creator's full demonstration and explanation.*
