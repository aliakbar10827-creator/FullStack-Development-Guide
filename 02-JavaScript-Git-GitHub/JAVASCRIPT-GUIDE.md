# JavaScript Guide — Beginner to Intermediate

## 1. What is JavaScript?

JavaScript is a programming language used to make websites interactive. It can respond to clicks, validate forms, update page content, request data from APIs and run server-side with Node.js.

## 2. Add JavaScript to HTML

```html
<script src="script.js" defer></script>
```
Use an external file for most projects. `defer` lets the browser download the script while parsing HTML and runs it after the document has been parsed.

## 3. Variables: let, const and var

```js
let age = 16;
const country = "Pakistan";
age = 17;
console.log(age); // 17
```
- `let`: block-scoped variable; can be reassigned.
- `const`: block-scoped binding; cannot be reassigned. Objects and arrays declared with const can still have their contents changed.
- `var`: function-scoped (or global-scoped outside a function); older style, usually avoid in new code.

A variable declared with `let` or `const` cannot be declared again in the same scope.

## 4. Data types

Primitive types: string, number, boolean, undefined, null, bigint and symbol. Objects are reference values; arrays and functions are objects.

```js
const name = "Ali";
const score = 90;
const passed = true;
let result;
const emptyValue = null;
console.log(typeof name); // "string"
console.log(typeof score); // "number"
```
Note: `typeof null` returns `"object"` for historical reasons. Use `Array.isArray(value)` to check whether a value is an array.

## 5. Operators

- Arithmetic: `+`, `-`, `*`, `/`, `%`, `**`.
- Assignment: `=`, `+=`, `-=`, `*=`.
- Comparison: `===`, `!==`, `>`, `<`, `>=`, `<=`.
- Logical: `&&`, `||`, `!`.
- Nullish coalescing: `??`.
- Optional chaining: `?.`.

Prefer strict equality (`===`) because it compares without automatic type conversion.

## 6. Type conversion and coercion

Conversion is when you deliberately change a value's type. Coercion is automatic conversion by JavaScript in certain operations.

```js
console.log(Number("25")); // 25
console.log(String(25));   // "25"
console.log("5" + 2);      // "52"
console.log("5" - 2);      // 3
```
The plus operator can join strings; other arithmetic operators often convert numeric strings to numbers. Do not rely on confusing implicit conversions.

## 7. Conditions

```js
const marks = 75;
if (marks >= 50) {
  console.log("Pass");
} else {
  console.log("Try again");
}
// Pass
```
Use `else if` for more conditions. A ternary expression is a short conditional expression: `const status = age >= 18 ? "Adult" : "Minor";`. Use `switch` when comparing one expression with several cases.

## 8. Loops

```js
for (let i = 1; i <= 3; i++) console.log(i);
// 1
// 2
// 3
```
- `for`: useful when you control the counter.
- `while`: repeats while a condition is true.
- `do...while`: runs its body at least once.
- `for...of`: iterates values in an iterable such as an array or string.
- `for...in`: iterates enumerable property keys; commonly used with objects, not usually the best choice for array values.

## 9. Functions

A function is reusable code that can receive inputs (parameters) and return a result.
```js
function add(a, b) {
  return a + b;
}
console.log(add(2, 3)); // 5
```
A parameter is the named input in the function definition; an argument is the value passed when calling it. `return` sends a result back and ends that function call.

## 10. Arrow functions

```js
const multiply = (a, b) => a * b;
console.log(multiply(3, 4)); // 12
```
Arrow functions have shorter syntax and do not create their own `this`. Use regular functions when you need a function's own `this`, such as some object methods or constructors.

## 11. Arrays

An array stores an ordered list of values.
```js
const fruits = ["apple", "banana"];
console.log(fruits[0]); // "apple"
fruits.push("mango");
console.log(fruits.length); // 3
```
Indexing starts at zero. Common methods: `push` adds at the end; `pop` removes the last item; `unshift` adds at the start; `shift` removes the first item; `includes` checks for a value; `slice` returns a portion without changing the original; `splice` can add/remove items in the original array.

## 12. Array iteration methods

```js
const numbers = [1, 2, 3];
console.log(numbers.map(n => n * 2));       // [2, 4, 6]
console.log(numbers.filter(n => n > 1));    // [2, 3]
console.log(numbers.find(n => n > 1));      // 2
numbers.forEach(n => console.log(n));       // 1 then 2 then 3
```
- `map`: creates a new array by transforming each item.
- `filter`: creates a new array with items that pass a test.
- `find`: returns the first matching item, or undefined.
- `forEach`: runs a callback for each item; it does not build a new result array.

## 13. Objects

Objects store information as key-value properties.
```js
const user = { name: "Ali", age: 16 };
console.log(user.name); // Ali
console.log(user["age"]); // 16
user.city = "Quetta";
```
Use dot notation when the property name is known. Use bracket notation for dynamic keys or keys that are not valid identifier names.

## 14. Destructuring, spread and rest

```js
const person = { name: "Ali", age: 16 };
const { name, age } = person;
const updated = { ...person, age: 17 };
function total(...values) { return values.reduce((sum, n) => sum + n, 0); }
console.log(name, age); // Ali 16
console.log(total(1, 2, 3)); // 6
```
Destructuring extracts values. Spread expands an iterable or object properties. Rest collects remaining values. Object spread is shallow, not a deep clone.

## 15. Scope, hoisting and TDZ

Scope controls where a variable can be accessed. Common scopes are global, function and block scope. JavaScript processes declarations before execution in ways often described as hoisting. `var` declarations are initialized as undefined; `let` and `const` are in a temporal dead zone (TDZ) until their declaration is evaluated. Accessing them earlier throws a ReferenceError.

## 16. Closures

A closure happens when a function remembers variables from the scope where it was created, even after that outer function has finished.
```js
function makeCounter() {
  let count = 0;
  return function () {
    count++;
    return count;
  };
}
const counter = makeCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```
Closures are useful for private state, callbacks and function factories.

## 17. The this keyword

The value of `this` depends on how a regular function is called. In an object method call, it usually refers to the object before the dot. Arrow functions inherit `this` from their surrounding scope. Avoid assuming `this` always means the object where a function was written.

## 18. DOM selection and updates

The DOM is the browser's object representation of an HTML document.
```js
const heading = document.querySelector("h1");
heading.textContent = "Hello, JavaScript!";
```
Use `querySelector` for the first matching element and `querySelectorAll` for all matches. Prefer `textContent` for plain text. Do not put untrusted user input into `innerHTML`.

## 19. Events and event listeners

```js
const button = document.querySelector("button");
button.addEventListener("click", () => {
  console.log("Button clicked!");
});
```
An event is something that happens, such as a click or key press. An event listener runs a function when that event occurs. Learn event objects, bubbling, capturing and event delegation.

## 20. JSON

JSON is a text format for exchanging data. It supports objects, arrays, strings, numbers, booleans and null.
```js
const user = { name: "Ali" };
const jsonText = JSON.stringify(user);
const parsedUser = JSON.parse(jsonText);
console.log(parsedUser.name); // Ali
```
JSON does not support functions or undefined values.

## 21. Promises

A Promise represents the eventual success or failure of an asynchronous operation. Its states are pending, fulfilled and rejected.
```js
const task = new Promise((resolve) => {
  resolve("Done");
});
task.then(value => console.log(value)); // Done
```
Use `then` for success, `catch` for errors and `finally` for cleanup.

## 22. Async and await

```js
async function getMessage() {
  return "Hello";
}
getMessage().then(console.log); // Hello
```
An async function always returns a Promise. `await` pauses that async function until a Promise settles; it does not block the entire JavaScript environment. Use try/catch to handle errors.

## 23. Fetch API

```js
async function loadUsers() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");
    if (!response.ok) throw new Error("Request failed: " + response.status);
    const users = await response.json();
    console.log(users);
  } catch (error) {
    console.error(error.message);
  }
}
loadUsers();
```
Fetch sends a network request and returns a Promise. Check `response.ok`: HTTP errors such as 404 do not automatically reject the fetch Promise. `response.json()` also returns a Promise.

## 24. ES modules

Use `export` to share values and `import` to use them in another module.
```js
// math.js
export const add = (a, b) => a + b;

// app.js
import { add } from "./math.js";
console.log(add(2, 4)); // 6
```
In a browser, load the entry file with `<script type="module" src="app.js"></script>`. Modules have their own scope.

## 25. Error handling

Use `try`, `catch` and optionally `finally` for errors. Throw clear errors when a function cannot complete its job. Do not silently ignore errors.

## 26. Browser storage

- `localStorage`: stores string values with no automatic expiry.
- `sessionStorage`: stores string values for a page session.
- Cookies: can be sent with HTTP requests and have security attributes.

Do not store passwords, secret API keys or sensitive authentication data in localStorage. Understand XSS and secure cookie settings before handling authentication.

## 27. Debugging

Use `console.log` for quick checks, browser DevTools breakpoints to pause code, and the console to inspect errors. Read the first useful error message and check the file and line it identifies.

## 28. Mini projects

1. Calculator.
2. To-do list with add/delete/complete.
3. Quiz app with score.
4. Weather app using a public API.
5. Product filter using array methods.
6. Form validation with helpful error messages.

## Final checklist

Understand variables, types, conditions, loops, functions, arrays, objects, DOM, events, scope, closures, promises, async/await, fetch and modules before moving deeply into React.
