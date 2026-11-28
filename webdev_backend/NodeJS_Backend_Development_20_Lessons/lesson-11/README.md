# Lesson 11 – Database Integration & Advanced Mongoose

> Category: Database

## Learning objectives
Connect MongoDB to Express and implement advanced Mongoose filtering, sorting, pagination, projection, lean, populate, aggregation, transactions and pooling.

## Data flow
```text
Client -> Express route -> Controller -> Service -> Mongoose -> MongoDB
Client <- JSON response <- Controller <- Service <------------------+
```

## Connection
```js
const mongoose = require('mongoose');

async function connectDB() {
  await mongoose.connect(process.env.MONGODB_URI);
  console.log('MongoDB connected');
}
module.exports = connectDB;
```
Connect before accepting normal application traffic and handle startup failure.

## Filtering and sorting
```js
const students = await Student.find({
  course: 'CSE',
  age: { $gte: 18 }
}).sort({ createdAt: -1 });
```
Whitelist client filters and validate values.

## Pagination
```js
const page = Math.max(Number(req.query.page) || 1, 1);
const limit = Math.min(Math.max(Number(req.query.limit) || 10, 1), 100);
const skip = (page - 1) * limit;

const students = await Student.find().skip(skip).limit(limit);
```
For large datasets, consider cursor/range pagination using a stable indexed key.

## Projection and lean
```js
const students = await Student.find().select('name email course -_id');
const plain = await Student.find().lean();
```
Projection limits returned fields. `lean()` returns plain objects without normal hydrated Mongoose document behavior; useful for read-only paths.

## Advanced populate
```js
Enrollment.find()
  .populate({ path: 'student', select: 'name email' })
  .populate({ path: 'course', select: 'title code' });
```
Avoid unnecessarily deep or broad population.

## Aggregation and `$lookup`
```js
Enrollment.aggregate([
  {
    $lookup: {
      from: 'students',
      localField: 'student',
      foreignField: '_id',
      as: 'studentDetails'
    }
  },
  { $unwind: '$studentDetails' }
]);
```

## Transactions
Transactions make multiple operations atomic when used on a supported MongoDB deployment.
```js
const session = await mongoose.startSession();
try {
  await session.withTransaction(async () => {
    await Account.updateOne(
      { _id: fromId },
      { $inc: { balance: -100 } },
      { session }
    );
    await Account.updateOne(
      { _id: toId },
      { $inc: { balance: 100 } },
      { session }
    );
  });
} finally {
  await session.endSession();
}
```
Use only when the business operation needs multi-document atomicity. Configure a supported replica set or sharded deployment.

## Pooling and errors
The MongoDB driver manages reusable connection pools. Configure limits based on app instance count and database capacity. Handle connection, validation, duplicate-key, cast, timeout and transaction errors.

## Interview / viva
1. Explain filter/sort/pagination.
2. What is projection?
3. lean() vs normal query?
4. What does `$lookup` do?
5. Why use transactions?
6. What is connection pooling?

## Assignments
1. Build database-backed Student CRUD.
2. Add filtering, sorting and pagination.
3. Add projection and lean queries.
4. Build an enrollment report using `$lookup`.
5. Demonstrate a transaction in a suitable environment.
