# Lesson 12 – Authentication & Password Security with bcrypt

> Category: Security

## Learning objectives
Understand authentication vs authorization, hashing vs encryption, bcrypt, salt/cost factor, secure registration and login.

## Authentication vs authorization
- Authentication: verifies identity — who are you?
- Authorization: checks permissions — what may you do?

## Password storage
Never store plaintext passwords. Hashing is one-way; encryption is reversible with a key. Passwords should use a dedicated password-hashing algorithm such as bcrypt, Argon2id or scrypt.

## bcrypt
```bash
npm install bcrypt
```
Hash:
```js
const bcrypt = require('bcrypt');
const passwordHash = await bcrypt.hash(password, 12);
```
Compare:
```js
const isMatch = await bcrypt.compare(enteredPassword, user.password);
```
The hash stores the salt and cost metadata needed for verification. Choose a cost factor suitable for deployment hardware and latency/security needs.

## User schema
```js
const userSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true },
  email: { type: String, required: true, unique: true, lowercase: true },
  password: { type: String, required: true, select: false },
  role: { type: String, enum: ['student', 'teacher', 'admin'], default: 'student' }
}, { timestamps: true });
```
`unique` creates an index, not a validator; handle duplicate-key errors.

## Registration flow
```text
Input -> Validate -> Normalize email -> Duplicate check
      -> bcrypt hash -> Save user -> Safe response
```

## Login flow
```text
Email/password -> Find user -> bcrypt.compare()
                         |             |
                       fail          match
                         |             |
                       401       Continue to session/token
```

## Security practices
- Never return password hashes.
- Use HTTPS.
- Validate input and rate-limit login.
- Use generic login errors where appropriate.
- Keep secrets outside source code.
- Consider breached-password checks and secure recovery.

## Interview / viva
1. Authentication vs authorization?
2. Hashing vs encryption?
3. What is bcrypt?
4. What is a salt?
5. What are salt rounds/cost factor?
6. What do hash() and compare() do?
7. Why handle duplicate email errors?

## Assignments
1. Create User model.
2. Implement registration with bcrypt.
3. Implement login with compare().
4. Test duplicate email, wrong password and invalid inputs.
