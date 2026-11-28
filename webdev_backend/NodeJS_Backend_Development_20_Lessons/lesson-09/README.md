# Lesson 9 – Express.js CRUD API & Error Handling – Advanced

> Category: Express

## Learning objectives
Design REST resources, implement CRUD, validate input, use correct status codes and centralize errors.

## Resource naming
```text
GET    /api/students
GET    /api/students/:id
POST   /api/students
PUT    /api/students/:id
PATCH  /api/students/:id
DELETE /api/students/:id
```
Prefer resource nouns and standard HTTP methods.

## Validation
Validate required fields, types, lengths, email formats, enum values, numeric ranges and identifiers. Never trust client input. Whitelist allowed fields.

## Response structure
Success:
```json
{"success":true,"message":"Student fetched","data":{"id":"123","name":"Aman"}}
```
Error:
```json
{"success":false,"message":"Student not found","error":{"code":"STUDENT_NOT_FOUND"}}
```

## Async/await error handling
```js
app.get('/api/example', async (req, res, next) => {
  try {
    const result = await someAsyncOperation();
    res.json({ success: true, data: result });
  } catch (error) {
    next(error);
  }
});
```
Express 5 forwards rejected route-handler promises automatically. In Express 4, use try/catch or an async wrapper.

## Custom error class
```js
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
  }
}
```
Central handler:
```js
app.use((err, req, res, next) => {
  const status = err.statusCode || 500;
  res.status(status).json({
    success: false,
    message: status === 500 ? 'Internal server error' : err.message
  });
});
```
Do not expose stack traces or internal details in production.

## Postman test cases
Test valid create, missing fields, invalid ID, duplicate record, not found, partial update and deletion.

## Interview / viva
1. Explain REST CRUD.
2. PUT vs PATCH?
3. Why validate request bodies?
4. What is centralized error handling?
5. Why use custom errors?
6. Explain 400, 404, 409 and 500.

## Assignments
1. Build complete in-memory Student CRUD.
2. Add validation and duplicate checks.
3. Add centralized error middleware.
4. Export a Postman collection with positive and negative tests.
