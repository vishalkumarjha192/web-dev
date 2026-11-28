# Lesson 14 – Advanced API Security & Authorization

> Category: Security

## Learning objectives
Apply Helmet, CORS, XSS/CSRF defenses, NoSQL injection prevention, rate limiting, secure cookies, JWT hardening and session management.

## Security layers
```text
HTTPS -> Security headers/CORS -> Rate limit -> Validate input
      -> Authenticate -> Authorize -> Business logic -> Database
```

## Helmet
```bash
npm install helmet
```
```js
const helmet = require('helmet');
app.use(helmet());
```
Helmet sets HTTP headers that help mitigate common web vulnerabilities. Configure CSP for the actual frontend/deployment.

## CORS
CORS is a browser-enforced mechanism controlling whether frontend JavaScript from another origin can read a response.
```bash
npm install cors
```
```js
app.use(cors({
  origin: ['https://your-frontend.example'],
  methods: ['GET', 'POST', 'PATCH', 'DELETE'],
  credentials: true
}));
```
CORS is not authentication and does not stop non-browser clients from calling an API.

## XSS and CSRF
- XSS: prevent unsafe HTML insertion, encode output for its context, sanitize intentionally allowed rich HTML and use CSP as defense in depth.
- CSRF: relevant to automatically attached cookie credentials. Use suitable SameSite settings, CSRF tokens or origin checks. CORS alone is not a complete CSRF defense.

## NoSQL injection
Do not pass raw user objects into MongoDB filters. Validate and whitelist fields/operators.
Bad:
```js
User.find(req.body);
```
Better:
```js
User.findOne({ email: validatedEmail });
```

## Rate limiting
```bash
npm install express-rate-limit
```
```js
const rateLimit = require('express-rate-limit');
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 5,
  standardHeaders: 'draft-8',
  legacyHeaders: false
});
app.use('/api/auth/login', loginLimiter);
```
For multi-instance production, use a shared store and correctly configure trusted proxies.

## Secure cookies
```js
res.cookie('refreshToken', token, {
  httpOnly: true,
  secure: true,
  sameSite: 'strict',
  path: '/api/auth/refresh'
});
```
Choose cookie policy for your deployment and include CSRF protections where needed.

## JWT and account recovery
Validate algorithm, issuer, audience and expiry. Rotate refresh tokens and detect reuse. Password reset/email verification should use single-use, expiring, cryptographically random tokens; store token hashes where practical and avoid account enumeration.

## Production checklist
HTTPS, strict CORS allowlist, security headers, validation, rate limits, safe errors, secret management, least-privilege DB user, cookie/CSRF strategy, safe logging and dependency updates.

## Interview / viva
1. What is Helmet?
2. What is CORS? Is it authentication?
3. Explain XSS and CSRF.
4. What is NoSQL injection?
5. Why rate-limit login?
6. Explain refresh-token rotation.
7. What makes a cookie secure?

## Assignments
1. Add Helmet and strict CORS.
2. Add login rate limiting.
3. Validate API inputs and whitelist query fields.
4. Design a CSRF strategy for cookie authentication.
5. Design password reset and email verification.
