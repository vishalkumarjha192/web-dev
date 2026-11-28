# Lesson 4 – Node.js Modules

> Category: Node.js foundations

## Learning objectives
Understand modules, CommonJS, ES Modules, require/import, exports, custom modules and module caching.

## What is a module?
A module is a reusable unit of code. It separates responsibilities and makes applications easier to maintain and test.

```text
Application
 |-- user module
 |-- database module
 |-- validation module
 `-- utility module
```

## CommonJS
`math.js`:
```js
function add(a, b) { return a + b; }
module.exports = { add };
```
`app.js`:
```js
const math = require('./math');
console.log(math.add(2, 3)); // 5
```

### exports vs module.exports
`exports` initially points to `module.exports`. Adding properties works:
```js
exports.name = 'Aman';
```
Reassigning `exports` alone does not replace the exported value. Use `module.exports = value` when replacing the export.

## ES Modules
```js
// math.js
export function add(a, b) { return a + b; }
export default function multiply(a, b) { return a * b; }
```
```js
// app.js
import multiply, { add } from './math.js';
console.log(add(2, 3), multiply(2, 3));
```
Configure ESM with `"type": "module"` or `.mjs` files as appropriate.

## Named and default exports
- Named exports are imported by exported name (aliases are allowed).
- A module has at most one default export.
- CommonJS and ESM have different loading and interoperability rules.

## Comparison
| CommonJS | ES Modules |
|---|---|
| `require()` | `import` |
| `module.exports` | `export` |
| Common in existing Node projects | Standard JS module system |
| Dynamic loading patterns | Static module structure; dynamic `import()` available |

## Module caching
CommonJS modules are cached after first loading by resolved filename. Requiring the same module again generally returns cached exports.

## Practical
Create `utils/calculator.js` and `utils/greeting.js`; export functions and import them from `app.js`. Repeat using ESM.

## Interview / viva
1. What is a module?
2. Explain require().
3. module.exports vs exports?
4. Named vs default exports?
5. CommonJS vs ESM?
6. What is module caching?

## Assignments
1. Build a calculator module.
2. Rebuild it using ESM.
3. Demonstrate module caching with a counter.
