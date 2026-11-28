# Lesson 3 – Node.js Runtime & NPM

> Category: Node.js foundations

## Learning objectives
Understand Node.js, V8, libuv, event loop, blocking/non-blocking I/O, REPL, npm, npx, package files and Nodemon.

## Node.js
Node.js is a cross-platform JavaScript runtime built on V8. It is not a programming language or a web framework.

### Architecture
```text
JavaScript application
        |
        v
 Node.js APIs / bindings
       /       \
      v         v
   V8 engine   libuv
 (JS execution) (event loop + async I/O)
      \         /
       v       v
       Operating system
```
- **V8:** parses, compiles and executes JavaScript.
- **libuv:** supports the event loop and asynchronous I/O.
- **Event loop:** coordinates callbacks when asynchronous work completes.
- Many I/O operations are performed by the operating system or libuv thread pool.

## Blocking vs non-blocking
```js
const fs = require('fs');

// Blocking
const text = fs.readFileSync('notes.txt', 'utf8');
console.log(text);

// Non-blocking
fs.readFile('notes.txt', 'utf8', (err, data) => {
  if (err) return console.error(err);
  console.log(data);
});
console.log('This may print before the callback');
```
Prefer asynchronous I/O in request-handling code to avoid blocking the event loop.

## REPL
REPL = Read–Eval–Print–Loop. Start with `node`; try `2 + 3`; exit with `.exit`.

## npm and npx
```bash
npm init -y
npm install express
npm install -D nodemon
npx jest --version
```
npm manages packages and scripts. npx executes package binaries.

## package files
- `package.json`: metadata, scripts and dependency declarations.
- `package-lock.json`: resolved dependency tree for reproducible installation.
- `npm ci`: clean lockfile-based installation, useful in CI.

Example scripts:
```json
{
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "test": "jest"
  }
}
```

Nodemon watches files and restarts the process during development; it is not a production process manager.

## Interview / viva
1. What is Node.js?
2. Explain V8 and libuv.
3. Is Node.js single-threaded?
4. Explain the event loop.
5. Blocking vs non-blocking I/O?
6. npm vs npx?
7. package.json vs package-lock.json?

## Assignments
1. Initialize a Node project and add scripts.
2. Demonstrate sync and async file reading.
3. Explore the REPL.
