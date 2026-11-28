# Lesson 10 – MongoDB & Mongoose Deep Dive

> Category: Database

## Learning objectives
Understand SQL vs NoSQL, MongoDB architecture, BSON, ObjectId, CRUD, Mongoose schemas/models, validation, relationships, populate, aggregation and indexes.

## SQL vs NoSQL
| Relational database | MongoDB |
|---|---|
| Tables and rows | Collections and documents |
| Relational joins | Embedding, references, `$lookup` |
| SQL | MongoDB query language |
| Often fixed relational schema | Flexible document shape with optional validation |

## MongoDB terms
- Database: logical container.
- Collection: group of documents.
- Document: BSON record.
- BSON: binary-encoded document representation.
- ObjectId: common unique identifier type.

Example:
```js
{
  _id: ObjectId("..."),
  name: "Aman",
  email: "aman@example.com",
  course: "CSE"
}
```

## CRUD shell commands
```js
db.students.insertOne({ name: "Aman", course: "CSE" });
db.students.find({ course: "CSE" });
db.students.updateOne(
  { name: "Aman" },
  { $set: { course: "AI & ML" } }
);
db.students.deleteOne({ name: "Aman" });
```

## Mongoose
Mongoose is an ODM for MongoDB and Node.js. It provides schemas, models, validation, middleware and query helpers.

```bash
npm install mongoose
```

Schema/model:
```js
const mongoose = require('mongoose');

const studentSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true },
  email: { type: String, required: true, unique: true, lowercase: true },
  age: { type: Number, min: 16, max: 100 }
}, { timestamps: true });

module.exports = mongoose.model('Student', studentSchema);
```
`unique: true` creates an index; it is not a normal Mongoose validator. Handle duplicate-key errors.

## References and populate
```js
const enrollmentSchema = new mongoose.Schema({
  student: { type: mongoose.Schema.Types.ObjectId, ref: 'Student' },
  course: { type: mongoose.Schema.Types.ObjectId, ref: 'Course' }
});
```
```js
Enrollment.find().populate('student').populate('course');
```
Choose embedding or references based on access patterns and data lifecycle.

## Aggregation
```js
Student.aggregate([
  { $match: { course: 'CSE' } },
  { $group: { _id: '$course', total: { $sum: 1 } } }
]);
```

## Indexes and connections
Indexes speed suitable reads but consume storage and add write overhead. Index real query patterns.
```js
await mongoose.connect(process.env.MONGODB_URI);
```
Reuse managed application connections; do not connect once per request.

## Interview / viva
1. SQL vs NoSQL?
2. What is BSON?
3. What is ObjectId?
4. Schema vs model?
5. What is populate()?
6. What is aggregation?
7. Why use indexes?
8. Embedding vs referencing?

## Assignments
1. Create Student and Course models.
2. Implement Mongoose CRUD.
3. Demonstrate populate and aggregation.
4. Add an index and explain its purpose.
