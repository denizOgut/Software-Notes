
# API Design

API design follows predictable patterns. You'll pick a protocol, define your resources, and specify how clients pass data and get responses back.

![[Pasted image 20261205165138.png]]

# API Design Principles


1. **Design around ==resources==.** Use URLs to identify resources and HTTP methods to express actions. Examples include `GET /users/{id}/bookings` and `POST /payments`. [Resource modeling](https://www.hellointerview.com/learn/courses/system-design/lesson/foundations/api-design#resource-modeling)
2. **Be consistent.** Use the same naming conventions, parameter names, and response shapes across endpoints so clients can predict how they work.
3. **Follow HTTP semantics.** `GET` is read-only, `DELETE` requests resource removal, and `200 OK` indicates success.
4. **Keep requests ==stateless==.** Each request carries the credentials, parameters, and payload it needs. Any server can handle it, which simplifies horizontal scaling.
5. **Make retries safe.** `GET`, `PUT`, and `DELETE` are idempotent by HTTP semantics. Use ==**idempotency keys**== on `POST` operations such as bookings and payments to prevent duplicates.
6. **Paginate growing collections.** Paginate list endpoints from day one and enforce a ==**maximum page size**== to bound the work per request.
7. **Secure endpoints by default.** Require authentication unless an endpoint is explicitly public. Check that the caller is authorized to act on the specific resource.
8. **Preserve ==backward compatibility==.** Adding fields is usually safe. Renaming, removing, or changing the meaning of existing fields requires a versioning plan.
9. **Make errors actionable.** Use `4xx` for client errors and `5xx` for server errors. Include a machine-readable error code and a clear message explaining what went wrong and what the client can do next.

# Common API Patterns

The patterns below are how those principles show up in production systems, and they apply regardless of whether you choose REST, GraphQL, or RPC.

## Pagination

When you're dealing with large datasets, you can't return everything at once. Imagine an API that returns all events ever created, that could be millions of records which would be many gigabytes of data.

Instead, you need pagination to break large result sets into manageable chunks. There are two main approaches to pagination: offset-based and cursor-based.

### Offset-based Pagination

Offset-based pagination is the simplest approach and used by most websites. You specify how many records to skip and how many to return: `/events?offset=20&limit=10` gets records 21-30. **==This is intuitive and easy to implement, but it has problems with large datasets. If someone adds a new event while you're paginating through results, you might see duplicates or miss records as the data shifts.==**


### Cursor-based Pagination

Cursor-based pagination solves this by using a pointer to a specific record instead of counting from the beginning

```json
{
  "events": [...],
  "next_cursor": "cmd9atj3p000007ky19w1dpy2"
}
```

The cursor is typically an encoded reference to a specific record (like an ID or timestamp). This is more stable because it's not affected by new records being added, but it's harder to implement features like "jump to page 5."

**==For interviews, offset-based pagination is usually fine unless you're dealing with real-time data or the interviewer specifically asks about high-volume scenarios.==**

## Filtering and Sorting

Once you're paginating, clients will want to control which slice of the data they get and in what order.

The design work here isn't inventing the parameters, it's keeping them consistent. If events filter by status, bookings should too, not state. Once consumers learn the filter shape on one endpoint, they'll assume it works everywhere, and mismatched names across endpoints is one of the most common consistency violations in real API reviews.

## Idempotency Keys


A booking can succeed even if the client times out. Retrying the `POST` could book and charge the user twice, so the client generates ==**one idempotency key per intended booking**== and reuses it on every retry.

```http
POST /events/123/bookings
Idempotency-Key: 8e03978e-740c-4c2e-abd1-52f427d5c177

{
  "tickets": [{"section": "VIP", "quantity": 2}]
}
```

The server stores the key with the original result. On a retry with the same key, it ==**returns the stored response**==, preventing a duplicate booking or charge.

## Consistent Error Responses

Status codes tell the client what category of thing went wrong, but the response body is where you say what actually happened. The pattern is a consistent error envelope that looks the same on every endpoint:

```json
{
  "error": {
    "code": "SEAT_UNAVAILABLE",
    "message": "Section VIP has only 1 seat remaining"
  }
}
```

The code is a stable string that client code can branch on, so the mobile app can show a seat picker when it sees SEAT_UNAVAILABLE. The message is for humans and can change without breaking anyone. Keep the shape identical across every endpoint so consumers write their error handling once.

## Versioning Strategies

Versioning lets an API evolve while ==**keeping existing clients working**==. This matters especially for public APIs, where clients update on their own schedule.

==**URL versioning**== puts the version in the path, such as `/v1/events` or `/v2/events`. It’s the most common approach because the version is visible and easy to route to the right code.

==**Header versioning**== puts the version in a header such as `Accept-Version: v2` or `API-Version: 2`. It keeps the URL stable. The version is less visible and harder to test from a browser’s address bar.

# Security Considerations

## Authentication and Authorization

The first question your API needs to answer is: "Who is making this request, and are they allowed to do what they're asking?"

**Authentication** verifies identity - proving the user is who they claim to be. **Authorization** verifies permissions - checking if that authenticated user is allowed to perform the specific action they're requesting.

### API Keys vs JWT Tokens

> For most (but not all), interviews, authentication and authorization are not a focus. My advice would be to call out which endpoints require the user be authenticated and say that you'd rely on a [JWT](https://jwt.io/) or store the user's session in a database to authenticate the user.

#### API Keys


An API key is a ==**unique, randomly generated credential for an application**==. The client sends it in the `Authorization` header. The server looks up the key to identify the caller and apply its permissions and rate limits.

API keys are useful for ==**server-to-server communication**==, such as a booking service calling a payment service, and for third-party integrations that need programmatic access.

> If you're building a user-facing product with user-facing APIs, API keys are almost never the right choice. Users shouldn't be managing long cryptographic strings, and API keys don't expire or carry user context the way user sessions need to.


#### JWT (JSON Web Tokens)


After login, the server issues a ==**signed JWT**== containing claims such as the user ID, role, and expiration time.

```
{
  "user_id": "123",
  "email": "john@example.com",
  "role": "customer",
  "exp": 1640995200
}
```

Any service with the verification key can check the signature and expiration, then read the claims directly to make authorization decisions. This supports ==**stateless authentication**== across distributed services.

==Use **JWTs** for user sessions in web and mobile apps. Use **API keys** for service-to-service calls and third-party developer access.==

### Role-Based Access Control (RBAC)

RBAC assigns roles to users and permissions to roles:

```json
Roles:
- customer: can book tickets, view own bookings
- venue_manager: can create events, view sales for their venues
- admin: can access everything

User: john@example.com → Role: customer
User: manager@venue.com → Role: venue_manager
```

In your API design, you'd check both authentication and authorization:

```json
GET /bookings/{id}
1. Is the user authenticated? (valid JWT token)
2. Is the user authorized? (owns this booking OR is admin)
```

> At most, in an interview you'd just mention which endpoints can be accessed by which roles, though more times than not this distinction is not relevant.

## Rate Limiting and Throttling

Common strategies include:

- **Per-user limits**: 1000 requests per hour per authenticated user
- **Per-IP limits**: 100 requests per hour for unauthenticated requests
- **Endpoint-specific limits**: 10 booking attempts per minute to prevent ticket scalping

You typically implement rate limiting at the API gateway level or using middleware in your application. When limits are exceeded, return a `429 Too Many Requests` status code.