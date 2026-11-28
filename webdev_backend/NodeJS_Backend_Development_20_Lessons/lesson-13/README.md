# Lesson 13 – JWT Authentication & Authorization – Complete Deep Dive

> Category: Security

## Learning objectives
Understand JWT structure, signing, verification, access/refresh tokens, Bearer headers, middleware, roles, storage and revocation.

## JWT
JSON Web Token is a compact token format carrying signed claims. A signed JWT is not automatically encrypted; its payload can generally be decoded by anyone holding it.

## Structure
`HEADER.PAYLOAD.SIGNATURE`
- Header: token type and signing algorithm.
- Payload: claims such as subject, role and expiry.
- Signature: integrity/authenticity verification.

## Install and sign
```bash
npm install jsonwebtoken
```
```js
const jwt = require('jsonwebtoken');

const token = jwt.sign(
  { role: user.role },
  process.env.JWT_ACCESS_SECRET,
  {
    subject: user._id.toString(),
    expiresIn: '15m',
    issuer: 'student-assistant',
    audience: 'student-assistant-api'
  }
);
```
Use strong secrets/keys and explicit algorithm configuration. Never place passwords or sensitive private data in payloads.

## Verify
```js
const decoded = jwt.verify(token, process.env.JWT_ACCESS_SECRET, {
  algorithms: ['HS256'],
  issuer: 'student-assistant',
  audience: 'student-assistant-api'
});
```
Handle expired/invalid token errors and enforce required claims.

## Bearer header
```http
Authorization: Bearer <access-token>
```

## Authentication middleware
```js
function authenticate(req, res, next) {
  const header = req.headers.authorization;
  if (!header || !header.startsWith('Bearer ')) {
    return res.status(401).json({ message: 'Authentication required' });
  }
  try {
    req.user = jwt.verify(header.slice(7), process.env.JWT_ACCESS_SECRET, {
      algorithms: ['HS256']
    });
    next();
  } catch {
    return res.status(401).json({ message: 'Invalid or expired token' });
  }
}
```
Production verification should enforce issuer, audience and required application claims.

## Role authorization
```js
const allowRoles = (...roles) => (req, res, next) => {
  if (!roles.includes(req.user.role)) {
    return res.status(403).json({ message: 'Forbidden' });
  }
  next();
};
```
Also enforce resource ownership and permissions server-side.

## Access vs refresh tokens
- Access token: short-lived API credential.
- Refresh token: longer-lived credential used to obtain new access tokens.
Rotate refresh tokens, persist session/token identifiers securely, detect reuse and revoke token families.

## Storage and logout
Cookie and browser-storage choices have trade-offs. HttpOnly/Secure/SameSite cookies reduce JavaScript access but require CSRF analysis. Logout should revoke the refresh-token session. Short-lived access tokens may remain valid until expiry unless revocation checks are implemented.

## Interview / viva
1. Explain JWT header, payload and signature.
2. Is JWT encrypted by default?
3. What do jwt.sign() and jwt.verify() do?
4. Access vs refresh token?
5. 401 vs 403?
6. How can logout/revocation work?

## Assignments
1. Integrate JWT with Lesson 12 bcrypt login.
2. Create protected profile route.
3. Implement admin/teacher/student role checks.
4. Design refresh-token rotation and logout.
5. Test valid, expired and malformed tokens.
