# Lesson 1 – Introduction to Backend Development

> Category: Foundations

## Learning objectives
Understand frontend/backend roles, client–server architecture, APIs, servers, databases and the backend request lifecycle.

## Core notes
**Backend development** is server-side application development. A backend receives requests, validates input, executes business rules, reads/writes data, communicates with external services and returns responses.

| Frontend | Backend |
|---|---|
| User interface and interaction | Business logic and data processing |
| Usually runs in browser | Runs in server/runtime environment |
| React, HTML, CSS | Node.js, Express, database |
| Calls APIs | Exposes APIs |

### Client–server architecture
```text
User -> Browser / React -> HTTP request
                         |
                         v
                  Node.js / Express
                    /          \
                   v            v
               MongoDB       External APIs
                   \            /
                    v          v
                    HTTP response
```

### Backend responsibilities
1. Routing and request handling.
2. Input validation and sanitization.
3. Authentication and authorization.
4. Business logic.
5. Database access.
6. Error handling and logging.
7. Security, performance and deployment.

An **API** is an interface that allows software components to communicate. An endpoint is a method/path combination such as `GET /api/students`.

### Request lifecycle
Client → network → server → middleware → route → controller/service → database/provider → response.

### Example response
```json
{
  "success": true,
  "message": "Students fetched",
  "data": []
}
```

## Interview / viva
1. What is backend development?
2. Differentiate frontend, backend and full-stack.
3. Explain client–server architecture.
4. What is an API and endpoint?
5. What are the main responsibilities of a backend?

## Assignments
1. Draw an architecture diagram for an online shopping app.
2. Design five endpoints for a student portal.
3. Explain the lifecycle of a login request.
