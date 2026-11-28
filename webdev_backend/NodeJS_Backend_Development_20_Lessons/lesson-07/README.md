# Lesson 7 – Express.js Introduction & Setup

> Category: Express

## Learning objectives
Understand Express, install it, create a server, handle HTTP methods and build a basic Student REST API.

## What is Express?
Express is a minimalist Node.js web framework providing routing, middleware and convenient request/response helpers. Node's `http` module can create servers directly; Express simplifies common web application tasks.

## Setup
```bash
mkdir student-api
cd student-api
npm init -y
npm install express
npm install -D nodemon
```

## First server
```js
const express = require('express');
const app = express();

app.use(express.json());

app.get('/', (req, res) => {
  res.send('Welcome to Express');
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server on ${PORT}`));
```

## Request and response
- `req`: request data including `params`, `query`, `headers`, `body`.
- `res`: response methods such as `status()`, `json()`, `send()` and `end()`.

## HTTP methods
```js
app.get('/students', (req, res) => res.json([]));

app.post('/students', (req, res) => {
  res.status(201).json(req.body);
});

app.put('/students/:id', (req, res) => {
  res.json({ id: req.params.id, ...req.body });
});

app.patch('/students/:id', (req, res) => {
  res.json({ id: req.params.id, updated: req.body });
});

app.delete('/students/:id', (req, res) => res.status(204).end());
```
These are in-memory demonstrations, not persistent database operations.

## Postman practical
Test GET, POST, PUT, PATCH and DELETE. For JSON requests set `Content-Type: application/json` and add a raw JSON body.

## Interview / viva
1. What is Express?
2. Express vs Node HTTP module?
3. What does app.listen() do?
4. Explain req and res.
5. Why use express.json()?
6. GET vs POST?

## Assignments
1. Build a home route.
2. Create student GET/POST routes.
3. Implement in-memory CRUD.
4. Test all routes with Postman.
