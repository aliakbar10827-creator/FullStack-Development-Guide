# Next.js and TypeScript Guide

## Part A — TypeScript

### 1. What is TypeScript?

TypeScript is JavaScript with a static type system. It checks many mistakes while you write code, before the program runs. Browsers run JavaScript, so TypeScript is transformed into JavaScript by a toolchain.

### 2. Basic types

```ts
let username: string = "Ali";
let age: number = 16;
let isLearning: boolean = true;
let skills: string[] = ["HTML", "CSS"];
```
TypeScript can often infer a variable's type, so you do not need to write every annotation.

### 3. Functions

```ts
function add(a: number, b: number): number {
  return a + b;
}
```
The parameter types describe accepted inputs; the return type describes the result.

### 4. Objects and type aliases

```ts
type User = {
  name: string;
  age: number;
  city?: string;
};
const user: User = { name: "Ali", age: 16 };
```
The question mark makes a property optional.

### 5. Interfaces

Interfaces describe object shapes and can be extended:
```ts
interface Product {
  id: number;
  title: string;
}
```
Both type aliases and interfaces are useful for describing data. Learn their overlap and differences rather than assuming one always replaces the other.

### 6. Union types and narrowing

```ts
function printId(id: string | number) {
  if (typeof id === "string") {
    console.log(id.toUpperCase());
  } else {
    console.log(id.toFixed(0));
  }
}
```
A union allows one of several types. Narrowing checks which type is present before using type-specific features.

### 7. Generics

Generics let a function or type work with different types while keeping type information.
```ts
function identity<T>(value: T): T {
  return value;
}
```

### 8. React with TypeScript

Type component props:
```tsx
type GreetingProps = { name: string };
function Greeting({ name }: GreetingProps) {
  return <h1>Hello, {name}</h1>;
}
```
Use the type definitions provided by React and your framework rather than using `any` everywhere. Prefer `unknown` when a value's type is not known and narrow it safely.

## Part B — Next.js

### 9. What is Next.js?

Next.js is a React framework. It provides routing, rendering options, server-side capabilities, build tools and conventions for full web applications.

### 10. Create a project

Use the official create-next-app setup and follow its prompts:
```bash
npx create-next-app@latest my-next-app
cd my-next-app
npm run dev
```
Choose TypeScript and the recommended options if you want to practise a modern setup.

### 11. App Router

The App Router uses folders and files in the `app` directory to define routes. For example, `app/about/page.tsx` defines the `/about` page.

### 12. Layouts and pages

A `page.tsx` file renders a route. A `layout.tsx` file provides shared UI around pages in its route segment. Use layouts for navigation and shared page structure.

### 13. Server and Client Components

In the App Router, components are Server Components by default. Use a Client Component when you need browser-only interactivity, state, effects or event handlers; add `"use client"` at the top of that file. Keep client boundaries as small as practical.

### 14. Data fetching

Server Components can fetch data on the server. Understand caching and revalidation settings because they affect whether data is reused or refreshed. Handle errors and loading states using the framework's supported patterns.

### 15. Route handlers

Route handlers define HTTP endpoints in the app using files such as `app/api/example/route.ts`. They can handle methods such as GET and POST. Validate inputs and protect private operations.

### 16. Dynamic routes

A folder such as `app/products/[id]/page.tsx` represents a dynamic route segment. Use the route parameter to load the matching item and handle missing records.

### 17. Images, fonts and metadata

Learn the Next.js Image component for image optimisation, font features and metadata exports for page titles and descriptions. Use correct image dimensions and meaningful alt text.

### 18. Environment variables

Store secrets in environment variables and never commit secret values. Variables prefixed with `NEXT_PUBLIC_` are exposed to browser code, so never put private secrets in them.

### 19. Deployment

Build and test the production version before deployment. Configure environment variables on the hosting platform and check build logs. Never assume development mode behaves exactly like production.

## Practice projects

1. Typed React task list.
2. Next.js portfolio with About and Projects pages.
3. Product catalogue with dynamic product pages.
4. Small dashboard that loads data from an API.

## Important advice

Learn React fundamentals before Next.js. TypeScript is easier when you already understand JavaScript objects, functions, arrays and modules.
