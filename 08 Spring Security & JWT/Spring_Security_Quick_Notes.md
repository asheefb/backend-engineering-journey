# TalentFlow -- Spring Security Quick Revision Notes

> **Purpose:** Quick revision of the Spring Security concepts discussed
> before implementing them in TalentFlow.\
> **Status:** Concepts covered; implementation and testing are still
> pending.

------------------------------------------------------------------------

## 1. Big Picture: Request Security Flow

A request to a protected TalentFlow API typically follows this flow:

``` text
Frontend / Client
       |
       | HTTP request
       v
Spring Security Filter Chain
       |
       v
Authentication
(Who are you?)
       |
       +---- Not authenticated ----> 401 Unauthorized
       |
       v
SecurityContextHolder
(holds current Authentication)
       |
       v
Authorization
(Are you allowed to do this?)
       |
       +---- Not allowed ----------> 403 Forbidden
       |
       v
Controller -> Service -> Repository -> Database
```

**Remember:** - Authentication identifies the caller. - Authorization
checks the caller's permissions. - `401` generally means authentication
is missing or invalid. - `403` generally means the caller is
authenticated but lacks permission.

------------------------------------------------------------------------

## 2. Spring Security Core Components

### SecurityFilterChain

-   A chain of servlet filters through which incoming requests pass.
-   Applies security rules such as which URLs are public and which
    require authentication.
-   Can include authentication filters, authorization checks, exception
    handling, and other security filters.

### UsernamePasswordAuthenticationFilter

-   Commonly used by Spring Security's form-login flow.
-   Extracts username and password from a login request.
-   Creates an unauthenticated `UsernamePasswordAuthenticationToken`.
-   Passes it to the `AuthenticationManager`.
-   A REST API using JWT commonly has a custom login endpoint/service
    and a custom JWT filter instead of relying on form login.

### AuthenticationManager

-   Coordinates authentication.
-   The common implementation, `ProviderManager`, delegates to a
    suitable `AuthenticationProvider`.

### AuthenticationProvider

-   Performs the actual authentication method.
-   For database username/password authentication, a common provider is
    `DaoAuthenticationProvider`.
-   It uses `UserDetailsService` to load the user and `PasswordEncoder`
    to verify the submitted password.

### UserDetailsService

-   Loads user information, usually from the database.
-   Returns a `UserDetails` object containing username, encoded
    password, account status, and authorities.
-   It does **not** itself compare the submitted password with the
    stored password.
-   Password verification is handled by the authentication provider
    using `PasswordEncoder`.

### Authentication flow -- username/password

``` text
Login request
     |
     v
Authentication filter / login service
     |
     v
Unauthenticated Authentication token
     |
     v
AuthenticationManager
     |
     v
AuthenticationProvider
     |
     +------> UserDetailsService -----> Database
     |
     +------> PasswordEncoder verifies password
     |
     v
Authenticated Authentication
```

```
              Login Request
                    |
                    v
          AuthenticationManager
                    |
                    v
        DaoAuthenticationProvider
                    |
          +---------+---------+
          |                   |
          v                   v
 CustomUserDetailsService  PasswordEncoder
          |                   |
          v                   |
      Database                |
          |                   |
          v                   |
    CustomUserDetails --------+
                    |
                    v
          Password Verification
                    |
             +------+------+
             |             |
          Success        Failure
```

------------------------------------------------------------------------

## 3. SecurityContext and SecurityContextHolder

### Authentication object

Usually contains: - `principal` -- the authenticated identity (often a
`UserDetails` object). - `credentials` -- credentials used during
authentication; sensitive credentials should not be retained
unnecessarily. - `authorities` -- roles and permissions granted to the
user. - `isAuthenticated()` -- indicates whether authentication has been
established.

### SecurityContext

-   Holds the current `Authentication` object.

### SecurityContextHolder

-   Provides access to the current `SecurityContext`.
-   The default strategy is thread-local based.

Example:

``` java
Authentication authentication =
    SecurityContextHolder.getContext().getAuthentication();

String username = authentication.getName();
Collection<? extends GrantedAuthority> authorities =
    authentication.getAuthorities();
```

**Thread-local note:** A server commonly reuses threads from a thread
pool. Spring Security manages and clears the security context at the
appropriate point so one request's identity does not leak into another
request handled by the same thread.

------------------------------------------------------------------------

## 4. JWT Authentication Flow

For TalentFlow, the planned approach is JWT authentication using the
`Authorization` header.

``` text
User logs in
    |
    v
Backend verifies credentials
    |
    v
Backend issues JWT
    |
    v
Frontend stores token
    |
    v
Frontend sends later API request
Authorization: Bearer <JWT>
    |
    v
Custom JWT filter (commonly OncePerRequestFilter)
    |
    v
Extract and validate token
(signature, expiry, expected claims, etc.)
    |
    +---- Invalid / expired ----> No authenticated context
    |
    v
Create authenticated Authentication
    |
    v
Set it in SecurityContextHolder
    |
    v
Authorization checks
    |
    v
Controller
```

### Important JWT points

-   A JWT filter validates an existing token; it does not generate the
    token.
-   `OncePerRequestFilter` is a convenient base class for a filter
    intended to run once per request dispatch in its lifecycle. Dispatch
    behaviour has some nuances.
-   Redis does not replace the JWT filter. Redis can support revocation,
    token-version checks, or other server-side state.
-   A stateless JWT setup generally does not need to load the user from
    the database on every request. However, an application may query a
    database or Redis to check current account status, permissions, or
    revocation.

### JWT claims and permission changes

JWT claims do not change after a token is issued.

If a user's role or permission is embedded in the JWT and authorization
trusts those claims, a database change will not automatically update the
already-issued token.

Possible strategies: 1. Use short-lived access tokens. 2. Load current
permissions from the database or cache. 3. Use a token version and
compare it with the current user version. 4. Revoke tokens using a
denylist/blacklist.

### JWT logout and Redis denylist

A signed JWT cannot normally have its expiry modified in-place.

One common logout approach: - Give the token a unique identifier (`jti`)
or store a token identifier/hash. - Add the token identifier to a Redis
denylist when the user logs out. - Set the Redis TTL to the token's
remaining lifetime. - Check the denylist during JWT validation. - The
client should also delete its local copy of the token.

------------------------------------------------------------------------

## 5. Roles, Permissions and GrantedAuthority

A common database-driven RBAC (Role-Based Access Control) design:

``` text
users
  |
  | user_roles
  v
roles
  |
  | role_permissions
  v
permissions
```

Example tables: - `users` - `roles` - `permissions` - `user_roles` -
`role_permissions`

Example: - Role: `ROLE_HR` - Permissions: `EMPLOYEE_READ`,
`EMPLOYEE_UPDATE` - Role: `ROLE_ADMIN` - Permissions: `EMPLOYEE_READ`,
`EMPLOYEE_UPDATE`, `EMPLOYEE_DELETE`

### GrantedAuthority

-   Spring Security represents roles and permissions as
    `GrantedAuthority` values.
-   `UserDetailsService` (or another user-loading component) can load
    roles and permissions and map them to `SimpleGrantedAuthority`.
-   Spring Security does not automatically know your application's
    database role/permission relationships. Your application must load
    and map them.

### `hasRole` vs `hasAuthority`

``` java
hasRole("ADMIN")
```

-   By default, checks for the authority `ROLE_ADMIN`.

``` java
hasAuthority("EMPLOYEE_DELETE")
```

-   Checks for the exact authority string `EMPLOYEE_DELETE`.

A role is commonly represented as a `GrantedAuthority`, but not every
authority is a role. A permission such as `EMPLOYEE_DELETE` is also an
authority.

**Design reminder:** Use role checks when access is genuinely
role-based; use permission checks for fine-grained actions.

------------------------------------------------------------------------

## 6. Method-Level Security

Enable method security in configuration:

``` java
@EnableMethodSecurity
```

Example:

``` java
@PreAuthorize("hasAuthority('EMPLOYEE_DELETE')")
public void deleteEmployee(Long employeeId) {
    // delete employee
}
```

### Common annotations

-   `@PreAuthorize` -- checks access before the method executes.
-   `@PostAuthorize` -- checks access after the method returns; useful
    for checking the returned object. It does not undo side effects that
    already happened.
-   `@Secured` -- role-oriented method security.
-   `@RolesAllowed` -- JSR-250 role-based security (when
    enabled/configured).

### How `@PreAuthorize` works conceptually

``` text
Caller invokes Spring-managed service method
                 |
                 v
          Spring AOP proxy
                 |
                 v
      Method security interceptor
                 |
                 v
     Evaluate @PreAuthorize expression
          /                 \
      Allowed              Denied
        |                    |
        v                    v
  Execute method      AccessDeniedException
```

**Important proxy limitation:** Spring method security is proxy-based. A
method calling another secured method on the same object using
`this.someMethod()` can bypass the proxy, so the annotation may not be
applied to that self-invocation.

### URL security + method security

-   URL-level security protects HTTP routes.
-   Method-level security protects service methods regardless of which
    controller path calls them, provided the call passes through the
    Spring proxy.
-   They can be used together as defence in depth.

------------------------------------------------------------------------

## 7. CSRF -- Cross-Site Request Forgery

### What is CSRF?

An attacker tricks a user's browser into sending an unwanted
state-changing request to a website where the user is already
authenticated.

This is especially relevant when the browser automatically attaches
credentials, such as session cookies.

### Typical CSRF idea

``` text
User is logged in to a trusted website
             |
             v
Browser has an authentication cookie
             |
             v
User visits an attacker-controlled website
             |
             v
Attacker's page causes a request to trusted website
             |
             v
Browser automatically attaches the cookie
             |
             v
Server may mistake it for the user's intended action
```

### CSRF token

-   The application requires an additional CSRF token on state-changing
    requests.
-   The server validates the token along with the user's authentication.
-   The authentication cookie proves the session identity; the CSRF
    token helps verify that the request came through the expected
    application flow.

### CSRF and JWT storage

-   JWT stored in `localStorage` and manually attached as an
    `Authorization: Bearer` header is generally less exposed to
    traditional CSRF because the browser does not automatically attach
    that header to cross-site requests.
-   This does **not** mean the application has no security risks.
    Cross-Site Scripting (XSS) can expose tokens accessible to
    JavaScript.
-   JWT stored in cookies is automatically sent by the browser, so CSRF
    protection may still be needed depending on cookie and application
    design.

**TalentFlow note:** The current plan is JWT in the Authorization
header. Confirm the final token-storage and refresh-token design before
deciding the exact CSRF configuration.

------------------------------------------------------------------------

## 8. CORS -- Cross-Origin Resource Sharing

### What is an origin?

An origin is made up of: - Scheme/protocol (for example, `http`) - Host
(for example, `localhost`) - Port (for example, `3000`)

These are different origins:

``` text
http://localhost:3000
http://localhost:8000
http://localhost:4000
```

Even though the hostname is the same, different ports mean different
origins.

### Why Postman works while the browser reports a CORS error

``` text
Postman
   |
   | Sends request directly to backend
   v
http://localhost:8000
   |
   v
Backend response

Browser frontend
   |
   v
http://localhost:3000
   |
   | Cross-origin request
   v
http://localhost:8000
   |
   v
Browser checks CORS response headers
   |
   +---- Origin not allowed ----> Browser blocks frontend access
   |
   +---- Origin allowed --------> Frontend can access response
```

-   CORS is enforced by browsers.
-   Postman is not subject to browser CORS enforcement.
-   CORS does not authenticate users or grant permission to access
    protected business data.
-   Spring Security authentication and authorization still apply after
    CORS is handled.

Example response header:

``` http
Access-Control-Allow-Origin: http://localhost:3000
```

If only `http://localhost:3000` is allowed, a browser frontend running
at `http://localhost:4000` is not allowed by that policy.

### CORS is not authorization

  -----------------------------------------------------------------------
  CORS                                Authentication / Authorization
  ----------------------------------- -----------------------------------
  Controls which browser origins may  Controls who the user is and what
  access a response                   the user may do

  Browser-enforced cross-origin       Enforced by the backend
  policy                              security/application

  Does not grant access to protected  Protects the API and its resources
  data                                
  -----------------------------------------------------------------------

A CORS-allowed frontend can still receive: - `401 Unauthorized` if the
request has no valid authentication. - `403 Forbidden` if the
authenticated user lacks the required permission.

------------------------------------------------------------------------

## 9. CORS Preflight and OPTIONS

Some cross-origin requests require a browser preflight check before the
actual request.

A preflight is an HTTP `OPTIONS` request. It asks the server whether the
intended origin, method, and headers are allowed.

Example: frontend wants to send a DELETE request with a JWT
Authorization header.

### Preflight request

``` http
OPTIONS /api/employees/10
Origin: http://localhost:3000
Access-Control-Request-Method: DELETE
Access-Control-Request-Headers: authorization
```

The backend responds with CORS headers describing what is allowed. If
the preflight succeeds, the browser sends the actual DELETE request.

``` text
Browser wants to send DELETE
          |
          v
Browser sends OPTIONS preflight
          |
          v
Backend evaluates CORS policy
          |
          +---- Not allowed ----> Browser does not send actual request
          |
          +---- Allowed --------> Browser sends DELETE
                                      |
                                      v
                              Backend security checks
                                      |
                                      v
                              Delete may execute if
                              authentication and
                              authorization succeed
```

**Remember:** - `OPTIONS` is an HTTP method. - The preflight `OPTIONS`
request checks whether the actual cross-origin request is permitted. -
The preflight itself does not delete or update the employee. - Not every
cross-origin request triggers a preflight. Simple requests may not need
one.

------------------------------------------------------------------------

## 10. Status Codes -- Quick Revision

  -----------------------------------------------------------------------
  Status                  Meaning                 Typical security
                                                  scenario
  ----------------------- ----------------------- -----------------------
  `200 OK`                Request succeeded       Authenticated and
                                                  authorized request
                                                  succeeded

  `401 Unauthorized`      Authentication is       Missing, expired, or
                          missing or invalid      invalid JWT

  `403 Forbidden`         Access is denied        Authenticated user
                                                  lacks required
                                                  authority
  -----------------------------------------------------------------------

A CORS failure is a browser-enforced access-to-response issue; it is not
the same thing as a backend `401` or `403`.

------------------------------------------------------------------------

## 11. TalentFlow Implementation Checklist

Use this as a checklist when moving from concepts to code.

-   [ ] Configure `SecurityFilterChain`.
-   [ ] Decide which endpoints are public and which require
    authentication.
-   [ ] Configure password hashing with `PasswordEncoder`.
-   [ ] Implement `UserDetailsService` to load users and authorities.
-   [ ] Implement login and JWT generation.
-   [ ] Implement a JWT validation filter using `OncePerRequestFilter`.
-   [ ] Set authenticated users in `SecurityContextHolder`.
-   [ ] Configure URL-level authorization.
-   [ ] Enable method security with `@EnableMethodSecurity`.
-   [ ] Add permission checks such as
    `@PreAuthorize("hasAuthority('EMPLOYEE_DELETE')")`.
-   [ ] Configure CORS for the actual frontend origin(s).
-   [ ] Ensure CORS preflight `OPTIONS` requests can be handled
    correctly by the security configuration.
-   [ ] Decide CSRF configuration based on how access and refresh tokens
    are stored and sent.
-   [ ] Test missing, invalid, expired, and valid JWTs.
-   [ ] Test users with different roles and permissions.
-   [ ] Test browser CORS behaviour separately from Postman API
    behaviour.
-   [ ] If implementing logout/revocation, add Redis denylist or another
    token-revocation strategy.

------------------------------------------------------------------------

## 12. Final Mental Model

``` text
CORS:
"May this browser origin access the response?"

Authentication:
"Who is making this request?"

Authorization:
"Is this authenticated user allowed to perform this action?"

CSRF:
"Can a cross-site attacker trick the browser into sending an authenticated action?"

JWT filter:
"Is the bearer token valid, and what Authentication should represent it?"

SecurityContextHolder:
"Where can the current request's code obtain the Authentication?"
```

**Learning status:** These topics have been discussed conceptually. Mark
them as implemented/completed only after coding, testing, and
demonstrating the behaviour in TalentFlow.
