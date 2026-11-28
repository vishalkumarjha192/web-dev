# Lesson 15 – Testing & Debugging Node.js Backend

> Category: Quality

## Learning objectives
Understand unit/integration testing, Jest, Mocha, Chai, Supertest, test databases, mocks, coverage and debugging.

## Testing levels
- Unit: tests a small function/module in isolation.
- Integration: tests interactions between connected components.
- End-to-end: tests a complete workflow across system boundaries.

## Jest
```bash
npm install -D jest
```
```json
{"scripts":{"test":"jest --runInBand","test:coverage":"jest --coverage"}}
```
Example:
```js
function sum(a, b) { return a + b; }
module.exports = sum;
```
```js
const sum = require('./sum');
test('adds numbers', () => {
  expect(sum(2, 3)).toBe(5);
});
```

## Mocha and Chai
Mocha is a test runner/framework. Chai provides assertion styles. Jest bundles a runner, assertions and mocking facilities. Choose a consistent stack.

## Supertest
```bash
npm install -D supertest
```
```js
const request = require('supertest');
const app = require('../src/app');

test('health endpoint responds', async () => {
  const response = await request(app).get('/api/health');
  expect(response.statusCode).toBe(200);
});
```
Export the Express app separately from the server listener so tests do not need a fixed port.

## Test database and mocks
Use an isolated test database, never production. Clean up records and close connections. Mock AI/email/payment providers for deterministic tests and no real quota spend.

## Security tests
Test invalid login, expired JWT, role restrictions, ownership checks, validation, rate limits and safe error responses.

## Coverage
Coverage can report statements, branches, functions and lines. High coverage does not guarantee correctness; test meaningful behavior and edge cases.

## Debugging
Use VS Code breakpoints, `node --inspect`, structured logs, stack traces in development and reproducible tests.

## Interview / viva
1. Unit vs integration testing?
2. Jest vs Mocha?
3. What is Chai?
4. What is Supertest?
5. Why use a test database?
6. What is mocking?
7. What does coverage measure?
8. How do you debug Node.js?

## Assignments
1. Test utility functions.
2. Test Express endpoints with Supertest.
3. Test registration and login.
4. Mock an external AI provider.
5. Generate coverage and explain uncovered branches.
