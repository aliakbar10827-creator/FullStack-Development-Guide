# React Guide — Beginner Notes

## 1. What is React?

React is a JavaScript library for building user interfaces from reusable components. A component describes a part of the screen.

## 2. Create a project

A common beginner setup is Vite:
```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```
Follow the prompts and use a current supported Node.js version. Vite prints the local development address.

## 3. JSX

JSX is a syntax extension that lets you write markup-like code inside JavaScript.
```jsx
function App() {
  return <h1>Hello React</h1>;
}
```
Return one parent element or a Fragment (`<>...</>`). Use `className` instead of HTML's `class`. Put JavaScript expressions inside curly braces.

## 4. Components

A component is usually a function that returns JSX. Component names start with a capital letter.
```jsx
function Welcome() {
  return <h2>Welcome!</h2>;
}
export default Welcome;
```
Split a large interface into small components with clear responsibilities.

## 5. Props

Props pass information from a parent component to a child. Treat props as read-only.
```jsx
function Greeting({ name }) {
  return <p>Hello, {name}</p>;
}
function App() {
  return <Greeting name="Ali" />;
}
```
The page displays “Hello, Ali”.

## 6. State and useState

State is data a component remembers between renders. Updating state asks React to render again.
```jsx
import { useState } from "react";
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Count: {count}</button>;
}
```
Do not directly mutate state arrays or objects. Create a new array/object when updating.

## 7. Events

Use event props such as `onClick`, `onChange` and `onSubmit`. Pass a function, not the result of calling it during render:
`onClick={handleClick}` is usually correct; `onClick={handleClick()}` calls it immediately.

## 8. Conditional rendering

Use normal JavaScript conditions:
```jsx
{isLoggedIn ? <p>Welcome back</p> : <p>Please sign in</p>}
```
Use `&&` for a simple conditional display when the left side is a boolean.

## 9. Rendering lists and keys

```jsx
const names = ["Ali", "Sara"];
return <ul>{names.map(name => <li key={name}>{name}</li>)}</ul>;
```
A key helps React identify items when a list changes. Use a stable unique ID when possible; avoid array indexes when items can be reordered or removed.

## 10. Forms

Use controlled inputs when React state should hold the current field value. Handle submit with `onSubmit`, prevent default browser navigation when appropriate, and validate user input. Always validate important data on the server too.

## 11. useEffect

`useEffect` synchronises a component with an external system, such as a subscription, timer or browser API. It is not needed for every calculation or event. Include correct dependencies and clean up subscriptions or timers when required.

## 12. useRef

`useRef` stores a value that persists between renders without causing a render when it changes. It is commonly used to access a DOM element or keep an interval ID.

## 13. Lifting state up

When sibling components need the same state, move that state to their closest common parent and pass values and callbacks through props.

## 14. Context

Context shares values across a component tree without manually passing props at every level. Use it for appropriate shared data such as theme or current user information; do not put every piece of state into context.

## 15. Routing

A routing library such as React Router maps URL paths to page components in a client-side React app. Learn route definitions, links, nested routes, route parameters and not-found pages.

## 16. Data fetching

Use `fetch` or a data-fetching library to request data. Represent loading, success and error states. Avoid making requests directly during render. Understand cancellation and stale responses for changing requests.

## 17. Custom hooks

A custom hook is a JavaScript function whose name starts with `use` and which can call other hooks. Use it to reuse stateful logic, not to create a component.

## 18. Performance basics

Keep state close to where it is used. Use stable keys. Learn `memo`, `useMemo` and `useCallback` only when profiling or a real need suggests them; they are not automatic speed buttons.

## 19. Common mistakes

- Mutating state directly.
- Missing list keys.
- Calling hooks inside conditions or loops.
- Using effects for values that can be calculated during render.
- Forgetting loading and error states.
- Passing a function call instead of a callback to an event prop.

## Projects

1. Counter and theme switcher.
2. To-do app.
3. Quiz application.
4. Product listing with search and filters.
5. Portfolio with multiple routes.
