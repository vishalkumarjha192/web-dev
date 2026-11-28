# Lesson 2 – HTTP Fundamentals

> Category: Foundations

## Learning objectives
Understand HTTP/HTTPS, request/response structure, methods, headers, bodies, status codes, REST and Postman.

## HTTP and HTTPS
HTTP is an application-layer protocol for client/server communication. HTTPS is HTTP protected by TLS, providing encryption in transit and server authentication. Production APIs should use HTTPS.

## Request structure
```http
POST /api/students HTTP/1.1
Host: localhost:5000
Content-Type: application/json
Authorization: Bearer <token>

{"name":"Aman","email":"aman@example.com"}
```
A request includes method, path, protocol, headers and optional body.

## Response structure
```http
HTTP/1.1 201 Created
Content-Type: application/json

{"success":true,"message":"Student created"}
```

## Methods
| Method | Purpose | Example |
|---|---|---|
| GET | Read | Fetch students |
| POST | Create/process | Register student |
| PUT | Replace | Replace student record |
| PATCH | Partial update | Update email |
| DELETE | Delete | Remove student |

GET is safe; PUT and DELETE are idempotent by HTTP definition. POST is generally not idempotent.

## Common headers
- `Content-Type`: body media type.
- `Accept`: acceptable response types.
- `Authorization`: credentials.
- `Cache-Control`: caching instructions.
- `Origin`: browser request origin.

## Status codes
| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthenticated / invalid credentials |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

## REST API conventions
Use resource nouns and HTTP methods:
```text
GET    /api/students
GET    /api/students/:id
POST   /api/students
PATCH  /api/students/:id
DELETE /api/students/:id
```

## Postman practical
Create requests, choose method and URL, add headers/body, send, then inspect status, headers, JSON and response time.

## Interview / viva
1. HTTP vs HTTPS?
2. PUT vs PATCH?
3. 401 vs 403?
4. Explain request and response structure.
5. What makes an API REST-oriented?

## Assignments
1. Write examples for all five methods.
2. Map ten scenarios to status codes.
3. Create a Postman collection for Student CRUD.
