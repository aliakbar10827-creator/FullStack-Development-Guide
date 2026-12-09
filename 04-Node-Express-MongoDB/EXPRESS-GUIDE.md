# Express.js Guide

## 1. What is Express?

Express is a web framework for Node.js. It helps create HTTP servers and APIs using routes and middleware.

## 2. Install Express

```bash
npm init -y
npm install express
```

## 3. First server

```js
const express = require("express");
const app = express();
const PORT = 3000;

app.get("/", (req, res) => {
  res.send("Hello from Express!");
});

app.listen(PORT, () => {
  console.log("Server running on port " + PORT);
});
```
Open the local server address in a browser. The response is “Hello from Express!”.

## 4. Request and response

- `req` represents the incoming request.
- `res` is used to send the response.
- `req.params` contains route parameters.
- `req.query` contains query-string values.
- `req.body` contains parsed request body data when the correct middleware is installed.

## 5. HTTP methods and REST

- GET: read a resource.
- POST: create or submit data.
- PUT: replace a resource.
- PATCH: partially update a resource.
- DELETE: remove a resource.

REST is an architectural style for designing networked APIs around resources. Use clear URLs such as `/api/products` and appropriate methods.

## 6. JSON middleware

```js
app.use(express.json());
```
This middleware parses incoming JSON request bodies. It does not make input trustworthy; validate the data after parsing.

## 7. Route parameters and query strings

```js
app.get("/users/:id", (req, res) => {
  res.json({ userId: req.params.id });
});
```
For `/users/42`, the response is `{"userId":"42"}`. Query strings such as `?page=2` are read from `req.query`.

## 8. Middleware

Middleware functions run during the request-response process. They can inspect or change the request, send a response, or call `next()` to continue. Middleware order matters.

## 9. Routers

Use `express.Router()` to split routes into separate files and mount them under a path such as `/api/users`. This keeps larger applications organised.

## 10. Status codes

Common codes:
- 200 OK: successful request.
- 201 Created: resource created.
- 204 No Content: successful response with no body.
- 400 Bad Request: invalid request.
- 401 Unauthorized: authentication is missing or invalid.
- 403 Forbidden: caller is not allowed.
- 404 Not Found: resource not found.
- 500 Internal Server Error: unexpected server failure.

Choose status codes based on what happened.

## 11. Validation

Validate required fields, types, lengths, formats and allowed values on the server. Reject invalid input with a clear 4xx response. Never depend only on front-end validation.

## 12. Error handling

Use a central error-handling middleware with the four arguments `(err, req, res, next)`. Pass errors to it with `next(err)`. In production, do not send stack traces or internal details to clients.

## 13. CORS

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls whether a page from one origin can read responses from another origin. Configure allowed origins carefully; CORS is not authentication.

## 14. Security basics

- Validate and sanitise inputs appropriately.
- Use HTTPS in production.
- Add sensible request size limits and rate limits.
- Use secure authentication and password hashing.
- Keep dependencies updated.
- Never expose secrets or internal stack traces.
- Apply access checks to every protected resource.

## 15. Testing APIs

Use an API client or automated tests to check successful requests, invalid input, missing resources, authentication failures and unexpected errors. Test more than just the happy path.

## Practice project

Build a task API:
- GET `/api/tasks`
- GET `/api/tasks/:id`
- POST `/api/tasks`
- PATCH `/api/tasks/:id`
- DELETE `/api/tasks/:id`

Start with in-memory data, then connect MongoDB using the next guide.
