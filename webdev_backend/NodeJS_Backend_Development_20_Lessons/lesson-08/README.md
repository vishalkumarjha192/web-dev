# Lesson 8 – Express.js Routing & Middleware – Deep Dive

> Category: Express

## Learning objectives
Understand static/dynamic routes, route/query parameters, routers, middleware types/order, authentication middleware, 404 and error handling.

## Routing
```js
app.get('/about', (req, res) => res.send('About'));
app.get('/students/:id', (req, res) => {
  res.json({ id: req.params.id });
});
```

For `/students/25?course=CSE`:
- `req.params.id` is `25`.
- `req.query.course` is `CSE`.

Path parameters identify a resource; query parameters commonly filter, sort or paginate.

## express.Router()
`routes/studentRoutes.js`:
```js
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => res.json([]));
router.get('/:id', (req, res) => res.json({ id: req.params.id }));

module.exports = router;
```
Mount it:
```js
app.use('/api/students', require('./routes/studentRoutes'));
```

## Middleware
Middleware receives `req`, `res` and `next`. It can execute code, modify request/response, end the response or pass control.

```js
function logger(req, res, next) {
  console.log(req.method, req.originalUrl);
  next();
}
app.use(logger);
```

Types:
- Application-level.
- Router-level.
- Built-in: `express.json()`, `express.urlencoded()`, `express.static()`.
- Third-party: e.g. Helmet and CORS.
- Error-handling: `(err, req, res, next)`.

## Execution order
```text
Request -> app middleware -> router middleware
        -> route handler -> response
                   |
                   v
             error middleware
```
Register middleware in the intended order. A not-found handler generally follows application routes.

## Authentication middleware introduction
```js
function requireAuth(req, res, next) {
  if (!req.headers.authorization) {
    return res.status(401).json({ message: 'Authentication required' });
  }
  next();
}
```
This only demonstrates middleware flow. It does not verify a token and is not production authentication.

## 404 and error handling
```js
app.use((req, res) => {
  res.status(404).json({ message: 'Route not found' });
});

app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ message: 'Internal server error' });
});
```

## Interview / viva
1. What is middleware?
2. What does next() do?
3. What is express.Router()?
4. Params vs query?
5. Why does middleware order matter?
6. What is error middleware?

## Assignments
1. Split student routes into a router.
2. Add request logging.
3. Add application- and router-level middleware.
4. Add 404 and centralized error handlers.
