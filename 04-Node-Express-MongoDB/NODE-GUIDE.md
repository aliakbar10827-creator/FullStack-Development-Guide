# Node.js Guide

## 1. What is Node.js?

Node.js is a JavaScript runtime that lets JavaScript run outside a web browser. It is commonly used to build servers, APIs, command-line tools and scripts.

## 2. Node.js and browser JavaScript

Both use JavaScript, but their available APIs differ. Browsers provide objects such as `document` and `window`; Node.js provides server-side APIs such as filesystem and process tools. Do not use browser-only DOM APIs in ordinary Node.js server code.

## 3. Check installation

```bash
node --version
npm --version
```
Install a current supported Long Term Support (LTS) release from the official Node.js website.

## 4. Run a JavaScript file

Create `app.js`:
```js
console.log("Hello from Node.js");
```
Run:
```bash
node app.js
```
Output:
```
Hello from Node.js
```

## 5. npm and package.json

npm is a package manager commonly used with Node.js. A `package.json` file describes a project, scripts and dependencies.
```bash
npm init -y
npm install express
npm install --save-dev nodemon
```
- A dependency is a package the application needs.
- A dev dependency is generally used for development or testing.
- `package-lock.json` records the resolved dependency tree; normally commit it for an application.

## 6. Modules

CommonJS uses `require` and `module.exports`. ES modules use `import` and `export`. Follow the module system configured for your project; do not mix syntaxes carelessly.

## 7. Built-in modules

Node.js includes modules such as `fs` for files, `path` for file paths, `os` for operating-system information and `http` for HTTP servers. Prefer promise-based filesystem APIs for modern async code.

## 8. Environment variables

Environment variables configure an application outside its source code.
```js
const port = process.env.PORT || 3000;
```
Keep private values in a local `.env` file when using a suitable environment loader. Add `.env` to `.gitignore`. Never commit database passwords or secret keys.

## 9. Asynchronous Node.js

Node.js uses an event loop to handle many I/O operations efficiently. Learn callbacks, Promises, async/await and error handling. CPU-heavy synchronous work can block the event loop and slow requests.

## 10. HTTP server basics

A server listens for HTTP requests and sends responses. Learn request methods, URL paths, headers, status codes and response bodies before using a framework.

## 11. Error handling and logging

Handle rejected Promises and unexpected errors. Return safe messages to clients; log useful diagnostic details on the server without exposing secrets or private user data.

## 12. Common mistakes

- Running commands in the wrong folder.
- Forgetting to install dependencies.
- Committing `.env` files.
- Mixing CommonJS and ES modules without configuration.
- Blocking the event loop with expensive synchronous work.
- Assuming every asynchronous operation succeeds.

## Practice

1. Node.js command-line greeting.
2. Read and write a simple JSON file.
3. Create a small HTTP server.
4. Build an API with Express using the next guide.
