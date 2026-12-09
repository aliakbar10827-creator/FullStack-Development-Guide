# Web, API, Security, Testing and Deployment Fundamentals

## 1. How a web request works

1. A user enters a URL or taps a link.
2. The browser resolves the domain and connects to the server.
3. The browser sends an HTTP request.
4. The server runs application logic and may query a database.
5. The server sends an HTTP response.
6. The browser displays or updates the page.

## 2. HTTP and HTTPS

HTTP is the protocol used for web communication. HTTPS is HTTP protected by TLS encryption and server identity checks. Use HTTPS for real websites, especially whenever users sign in or send private information.

## 3. Request and response parts

A request can include a method, path, headers and optional body. A response includes a status code, headers and optional body. Common methods include GET, POST, PUT, PATCH and DELETE.

## 4. Status codes

- 2xx: request succeeded.
- 3xx: redirection.
- 4xx: problem with the request or permission.
- 5xx: server failed to complete a valid request.

Common examples: 200, 201, 204, 400, 401, 403, 404, 409 and 500.

## 5. REST API design

Design URLs around resources, use HTTP methods consistently, return meaningful status codes and keep response formats predictable. Document required fields and possible errors. Avoid exposing database internals unnecessarily.

## 6. Authentication vs authorisation

Authentication asks “Who are you?” Authorisation asks “What are you allowed to do?” A logged-in user should not automatically be allowed to read or change every record. Check ownership and roles on the server for every protected action.

## 7. Password safety

Never save plain-text passwords. Use a trusted password-hashing library with a modern password-hashing algorithm such as Argon2id or bcrypt, configured appropriately. Password reset flows must use secure, expiring tokens and avoid revealing whether an account exists.

## 8. Sessions and tokens

A session stores server-recognised login state, commonly identified by a cookie. A token carries claims that a server verifies. Both approaches require careful expiry, storage, revocation and transport decisions. Secure, HttpOnly and SameSite cookie settings are important when using cookies. Do not place long-lived secrets in browser localStorage without understanding the risks.

## 9. Validation and sanitisation

Validate data on the server for type, format, size, range and allowed values. Use parameterised database operations or safe query APIs. Encode output for its context. Validation and output encoding solve different problems.

## 10. Common web security risks

Learn the OWASP Top 10, including broken access control, cryptographic failures, injection, insecure design, security misconfiguration, vulnerable components and authentication failures. Also understand cross-site scripting (XSS), cross-site request forgery (CSRF) and server-side request forgery (SSRF).

## 11. CORS and CSRF

CORS controls which browser origins can read cross-origin responses; it is not a replacement for authentication. CSRF tricks a browser into sending an unwanted authenticated request. Use appropriate SameSite cookie settings and CSRF protections for the app's authentication design.

## 12. Environment variables and secrets

Keep private configuration outside source code. Do not commit passwords, API keys, private certificates or production connection strings. If a secret is exposed, revoke or rotate it; deleting the line in a later commit is not enough.

## 13. Testing types

- Unit test: tests a small function or module.
- Integration test: tests connected parts, such as API and database.
- End-to-end test: tests a real user flow through the application.
- Manual test: a person checks behaviour directly.

Test successful cases, invalid input, unauthorised access, missing data and server failures.

## 14. Accessibility

Use semantic HTML, keyboard-friendly controls, labels, visible focus, descriptive links, useful alt text and sufficient contrast. Test the site with keyboard navigation and screen-reader-aware practices.

## 15. Performance

Optimise image size, avoid unnecessary JavaScript, split large bundles when useful, cache suitable responses, paginate large datasets and measure before changing code. Performance work should be guided by real measurements.

## 16. Deployment basics

A deployment publishes your app to an environment users can access. Configure production environment variables, build commands, start commands, database access and HTTPS. Check logs and test critical flows after deployment.

## 17. Domains and DNS

A domain is a human-readable name. DNS records help direct that name to the correct service. Learn common record types such as A, AAAA, CNAME and TXT. DNS changes may take time to appear everywhere.

## 18. Docker basics

Docker packages an application and its dependencies into an image that can run as a container. Learn images, containers, Dockerfiles, ports, volumes and environment variables after you understand how to run your app normally.

## 19. CI/CD

Continuous Integration (CI) automatically runs checks such as tests and linting when code changes. Continuous Delivery/Deployment (CD) automates preparing or releasing software. Start with a workflow that installs dependencies and runs tests.

## 20. Documentation

Document how to install, configure, run and test the project. Explain environment variables by name but never publish their secret values. Keep API examples and screenshots current.

## Final project checklist

- Responsive and accessible interface.
- Clear loading, empty and error states.
- Server-side validation.
- Authentication and authorisation where required.
- No secrets committed to Git.
- Database backups and access restrictions.
- Tests for important user journeys.
- HTTPS and production configuration.
- Useful README and API documentation.
