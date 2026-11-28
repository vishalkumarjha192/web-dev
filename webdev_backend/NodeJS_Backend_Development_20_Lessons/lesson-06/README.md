# Lesson 6 – Process Object & CLI

> Category: Node.js foundations

## Learning objectives
Use `process`, `process.argv`, `process.env`, cwd, exit, pid, platform, memory usage and standard streams to build CLI tools.

## process object
The global `process` object provides information and control over the current Node.js process.

| Property/method | Purpose |
|---|---|
| `process.argv` | Command-line arguments |
| `process.env` | Environment variables |
| `process.cwd()` | Current working directory |
| `process.exit()` | Exit process |
| `process.pid` | Process ID |
| `process.platform` | Operating system platform |
| `process.memoryUsage()` | Memory statistics |
| `stdin/stdout/stderr` | Standard streams |

## process.argv
Run:
```bash
node app.js Aman 21
```
```js
const name = process.argv[2];
const age = Number(process.argv[3]);
console.log({ name, age });
```
The first two entries are normally Node executable and script paths.

## Environment variables
```js
const port = process.env.PORT || 5000;
```
For local development:
```bash
npm install dotenv
```
```js
require('dotenv').config();
```
Never commit real credentials or production secrets.

## Process information
```js
console.log(process.pid);
console.log(process.platform);
console.log(process.cwd());
console.log(process.memoryUsage());
```

## Standard streams
- stdin: input.
- stdout: normal output.
- stderr: errors.
```js
process.stdout.write('Normal output\n');
process.stderr.write('Error output\n');
```

## Student Management CLI
Suggested commands:
```bash
node app.js add "Aman" aman@example.com
node app.js list
node app.js find 1
node app.js delete 1
```
Start with JSON-file persistence. Validate arguments, handle missing files and avoid unsafe file paths.

## Interview / viva
1. What is process?
2. Explain process.argv and process.env.
3. What does cwd() return?
4. stdout vs stderr?
5. What is a CLI application?
6. Why protect environment variables?

## Assignments
1. Build a calculator CLI.
2. Print process and memory information.
3. Build Student Management CLI with add/list/find/delete.
