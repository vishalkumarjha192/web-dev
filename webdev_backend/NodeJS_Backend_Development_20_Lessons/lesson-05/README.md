# Lesson 5 – Core Node.js Modules

> Category: Node.js foundations

## Learning objectives
Use built-in modules `fs`, `http`, `path`, `os`, `dns`, `url`; understand callbacks, Promises and async/await.

## Built-in modules
| Module | Use |
|---|---|
| `fs` | File/directory operations |
| `http` | HTTP servers and clients |
| `path` | Path manipulation |
| `os` | Operating-system information |
| `dns` | Domain name resolution |
| `url` | URL parsing and manipulation |

## fs – file system
```js
const fs = require('fs');

fs.writeFile('hello.txt', 'Hello Node', (err) => {
  if (err) return console.error(err);
  fs.readFile('hello.txt', 'utf8', (err, data) => {
    if (err) return console.error(err);
    console.log(data);
  });
});
```
Other methods: `appendFile`, `unlink`, `mkdir`, `readdir`, `stat`. Promise APIs are available through `fs/promises`.

## Sync, callbacks and async/await
```js
const fs = require('fs/promises');

async function readFile() {
  const data = await fs.readFile('hello.txt', 'utf8');
  console.log(data);
}
readFile().catch(console.error);
```
Sync calls block the JS thread. Async APIs allow other work to proceed.

## http
```js
const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ message: 'Hello Node' }));
});
server.listen(5000);
```

## path
```js
const path = require('path');
console.log(path.basename('/users/aman/file.txt'));
console.log(path.extname('file.txt'));
console.log(path.join('uploads', 'images', 'photo.png'));
console.log(path.resolve('uploads'));
```

## os
```js
const os = require('os');
console.log(os.platform(), os.arch());
console.log(os.cpus().length, os.totalmem(), os.freemem());
```

## dns and url
```js
const dns = require('dns');
dns.lookup('example.com', (err, address) => {
  if (err) return console.error(err);
  console.log(address);
});

const { URL } = require('url');
const url = new URL('https://example.com/products?id=10');
console.log(url.hostname, url.pathname, url.searchParams.get('id'));
```

## Practical: file manager
Create, read, append, list and delete files. Validate paths and prevent user input escaping the intended directory.

## Interview / viva
1. Name five core modules.
2. fs sync vs async?
3. Callback vs Promise?
4. What is async/await?
5. What does path.join() do?
6. What does dns.lookup() do?

## Assignments
1. Build a notes file manager.
2. Print system information.
3. Create a basic HTTP server.
4. Parse URL query parameters.
