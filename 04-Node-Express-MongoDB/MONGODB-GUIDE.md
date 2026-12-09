# MongoDB and Mongoose Guide

## 1. What is MongoDB?

MongoDB is a document database. It stores records as BSON documents, a binary representation related to JSON, grouped into collections.

## 2. Database, collection and document

- Database: contains collections.
- Collection: contains related documents.
- Document: one record made of fields and values.

Example document:
```json
{
  "name": "Ali",
  "age": 16,
  "skills": ["HTML", "CSS", "JavaScript"]
}
```

## 3. Flexible document structure

Documents in a collection can have different fields, but a good application should still follow a deliberate data model. Decide which data belongs together and how it will be queried.

## 4. CRUD

CRUD means Create, Read, Update and Delete.
- Create: insert a document.
- Read: find documents.
- Update: change fields.
- Delete: remove a document.

Learn the MongoDB operations `insertOne`, `find`, `findOne`, `updateOne` and `deleteOne`.

## 5. Query filters

A filter selects matching documents. For example, `{ age: { $gte: 18 } }` matches documents whose age is at least 18. Learn comparison operators, logical operators, sorting, projection and pagination.

## 6. Indexes

An index helps MongoDB find data more efficiently for supported queries, but indexes use storage and add work to writes. Create indexes based on actual query patterns, not on every field automatically.

## 7. Relationships and references

Related data can be embedded in one document or stored in separate documents and linked by references. Embedding is useful when related data is read together and has suitable size; references are useful for shared or separately managed data. Choose based on access patterns.

## 8. Mongoose

Mongoose is an Object Data Modeling (ODM) library for Node.js and MongoDB. It provides schemas, models, validation and query helpers. It is an optional library; it is not MongoDB itself.

## 9. Schema and model example

```js
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true },
  email: { type: String, required: true, unique: true },
  age: { type: Number, min: 0 }
}, { timestamps: true });

const User = mongoose.model("User", userSchema);
```
A schema describes document shape and rules used by Mongoose. A model is the object used to create and query documents. A unique index is a database constraint; handle duplicate-key errors because the `unique` option is not ordinary validation.

## 10. Connect safely

Read the connection string from an environment variable such as `process.env.MONGODB_URI`. Keep credentials private. Handle connection errors and do not start accepting requests until the database connection is ready.

## 11. Validation

Validate data in the API and in the database layer. Mongoose schema validation helps, but you should also validate request shapes and handle database errors. Never trust client input.

## 12. Authentication data

Never store a user's plain-text password. Store a strong password hash using a suitable password-hashing algorithm and library. Do not return password hash fields in API responses.

## 13. Backups and production

Use managed database access controls, least-privilege credentials, backups and monitoring. Restrict network access and avoid exposing the database publicly without protection.

## 14. Common mistakes

- Publishing the database connection string.
- Saving passwords as plain text.
- Forgetting to handle missing documents.
- Assuming `unique: true` is a validator.
- Adding indexes without understanding query needs.
- Returning private fields in API responses.

## Practice

Connect the task API from the Express guide to a MongoDB database. Add create, list, update and delete operations, validation, error handling and pagination.
