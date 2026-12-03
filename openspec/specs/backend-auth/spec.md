# Baseline: auth

<!-- Current-state baseline generated on 2026-12-03.
     Derived exclusively from source code. Every field below references the
     code location where it was identified.
     Baseline confidence: High
     Reason: All routes, services, models, middleware, and tests read end-to-end.
             The auth module is small, self-contained, and fully observable from code. -->

## EXISTING Requirements

---

### Group: API & Entry Points

#### Requirement: POST /api/users creates a new user

<!-- Evidence: src/app/routes/auth/auth.controller.ts :: router.post('/users') line 14 -->

The system SHALL accept a POST request to `/api/users` with a JSON body containing a `user` object having `email`, `username`, and `password` fields, and return a 201 status with the created user object including a JWT `token` field.

##### Scenario: Successful user creation

- GIVEN the provided email and username do not already exist in the database
- WHEN a POST request is sent to `/api/users` with body `{ "user": { "email": "test@example.com", "username": "testuser", "password": "secret123" } }`
- THEN the response status is 201
- AND the response body contains `{ "user": { "email": "...", "username": "...", "bio": null, "image": null, "token": "..." } }`

##### Scenario: Duplicate email rejection

- GIVEN a user with email `existing@example.com` already exists
- WHEN a POST request is sent to `/api/users` with that email
- THEN the response status is 422
- AND the response body contains `{ "errors": { "email": ["has already been taken"] } }`
<!-- Evidence: src/app/routes/auth/auth.service.ts :: checkUserUniqueness line 28-35 -->

##### Scenario: Duplicate username rejection

- GIVEN a user with username `existinguser` already exists
- WHEN a POST request is sent to `/api/users` with that username
- THEN the response status is 422
- AND the response body contains `{ "errors": { "username": ["has already been taken"] } }`
<!-- Evidence: src/app/routes/auth/auth.service.ts :: checkUserUniqueness line 28-35 -->

##### Scenario: Blank email rejection

- GIVEN a registration request with an empty or whitespace-only email
- WHEN a POST request is sent to `/api/users` with that body
- THEN the response status is 422
- AND the response body contains `{ "errors": { "email": ["can't be blank"] } }`
<!-- Evidence: src/app/routes/auth/auth.service.ts :: createUser line 44-46 -->

##### Scenario: Blank username rejection

- GIVEN a registration request with an empty or whitespace-only username
- WHEN a POST request is sent to `/api/users` with that body
- THEN the response status is 422
- AND the response body contains `{ "errors": { "username": ["can't be blank"] } }`
<!-- Evidence: src/app/routes/auth/auth.service.ts :: createUser line 48-50 -->

##### Scenario: Blank password rejection

- GIVEN a registration request with an empty or whitespace-only password
- WHEN a POST request is sent to `/api/users` with that body
- THEN the response status is 422
- AND the response body contains `{ "errors": { "password": ["can't be blank"] } }`
<!-- Evidence: src/app/routes/auth/auth.service.ts :: createUser line 52-54 -->

---

#### Requirement: POST /api/users/login authenticates and returns a token

<!-- Evidence: src/app/routes/auth/auth.controller.ts :: router.post('/users/login') line 30 -->

The system SHALL accept a POST request to `/api/users/login` with a JSON body containing `email` and `password`, validate the credentials against the stored bcrypt hash, and return the user object with a JWT `token`.

##### Scenario: Successful login

- GIVEN a user with email `test@example.com` and a stored bcrypt-hashed password exists
- WHEN a POST request is sent to `/api/users/login` with body `{ "user": { "email": "test@example.com", "password": "correct" } }`
- THEN the response status is 200
- AND the response body contains `{ "user": { "email": "...", "username": "...", "bio": ..., "image": ..., "token": "..." } }`

##### Scenario: Invalid credentials rejection

- GIVEN a user with email `test@example.com` exists but the password is wrong
- WHEN a POST request is sent to `/api/users/login` with that email and an incorrect password
- THEN the response status is 403
- AND the response body contains `{ "errors": { "email or password": ["is invalid"] } }`
<!-- Evidence: src/app/routes/auth/auth.service.ts :: login line 124-128 -->

##### Scenario: Non-existent user rejection

- GIVEN no user with the provided email exists
- WHEN a POST request is sent to `/api/users/login` with that email
- THEN the response status is 403
- AND the response body contains `{ "errors": { "email or password": ["is invalid"] } }`
<!-- Evidence: src/app/routes/auth/auth.service.ts :: login line 110-128 -->

---

#### Requirement: GET /api/user returns the authenticated user

<!-- Evidence: src/app/routes/auth/auth.controller.ts :: router.get('/user') line 45 -->

The system SHALL accept a GET request to `/api/user` with a valid JWT in the Authorization header, look up the user by the decoded ID, and return the user object with a new JWT token.

##### Scenario: Successful retrieval

- GIVEN a valid JWT is present in the Authorization header
- WHEN a GET request is sent to `/api/user`
- THEN the response status is 200
- AND the response body contains `{ "user": { "email": "...", "username": "...", "bio": ..., "image": ..., "token": "..." } }`

##### Scenario: Missing token rejection

- GIVEN no Authorization header is present
- WHEN a GET request is sent to `/api/user`
- THEN the response status is 401
- AND the response body contains `{ "status": "error", "message": "missing authorization credentials" }`
<!-- Evidence: src/main.ts :: global error handler line 32-38 -->

---

#### Requirement: PUT /api/user updates the authenticated user

<!-- Evidence: src/app/routes/auth/auth.controller.ts :: router.put('/user') line 61 -->

The system SHALL accept a PUT request to `/api/user` with a valid JWT and a body containing any subset of `email`, `username`, `password`, `image`, `bio`, update the corresponding fields, and return the updated user with a new token.

##### Scenario: Successful update

- GIVEN a valid JWT is present in the Authorization header
- WHEN a PUT request is sent to `/api/user` with body `{ "user": { "bio": "Updated bio" } }`
- THEN the response status is 200
- AND the response body contains the updated user object with a new `token`

---

### Group: Authentication Middleware

#### Requirement: JWT token validation middleware (auth.required)

<!-- Evidence: src/app/routes/auth/auth.ts :: auth.required line 14-19 -->

The system SHALL validate the JWT token from the Authorization header on protected routes using `express-jwt` middleware configured with the HS256 algorithm and a secret from `JWT_SECRET` environment variable (defaulting to `superSecret`).

##### Scenario: Valid Token

- GIVEN the Authorization header contains `Bearer <valid_jwt>` or `Token <valid_jwt>`
- WHEN a protected route is accessed
- THEN the request proceeds with `req.auth.user.id` populated from the token payload

##### Scenario: Invalid or missing token

- GIVEN the Authorization header is absent or contains an invalid/expired JWT
- WHEN a protected route is accessed
- THEN the middleware throws an `UnauthorizedError` caught by the global error handler returning 401
<!-- Evidence: src/main.ts :: global error handler line 33-38; src/app/routes/auth/auth.ts line 4-12 -->

##### Scenario: Token extraction from Bearer prefix

- GIVEN the Authorization header is `Bearer <token>`
- WHEN the `getTokenFromHeaders` function is called
- THEN it returns the token string after the `Bearer ` prefix

##### Scenario: Token extraction from Token prefix

- GIVEN the Authorization header is `Token <token>`
- WHEN the `getTokenFromHeaders` function is called
- THEN it returns the token string after the `Token ` prefix
<!-- Evidence: src/app/routes/auth/auth.ts :: getTokenFromHeaders line 4-12 -->

---

#### Requirement: Optional JWT middleware (auth.optional)

<!-- Evidence: src/app/routes/auth/auth.ts :: auth.optional line 20-25 -->

The system SHALL allow routes using `auth.optional` to proceed whether or not a valid JWT is present. When present and valid, `req.auth.user.id` is populated; when absent, the request proceeds without authentication context.

---

### Group: Business Rules

#### Requirement: Password hashing on creation

<!-- Evidence: src/app/routes/auth/auth.service.ts :: createUser line 58 -->

The system SHALL hash the user's plaintext password using bcrypt with a salt round of 10 before storing it in the database during user creation.

##### Scenario: Password is hashed

- GIVEN a registration request with password `secret123`
- WHEN the user is created
- THEN the stored password is a bcrypt hash of `secret123`, not the plaintext

---

#### Requirement: Password hashing on update

<!-- Evidence: src/app/routes/auth/auth.service.ts :: updateUser line 155-157 -->

The system SHALL re-hash the user's password using bcrypt with a salt round of 10 when the `password` field is included in a user update request.

---

#### Requirement: Input trimming

<!-- Evidence: src/app/routes/auth/auth.service.ts :: createUser lines 39-41; login lines 85-86 -->

The system SHALL trim whitespace from `email`, `username`, and `password` fields before processing during both registration and login.

---

#### Requirement: JWT payload structure

<!-- Evidence: src/app/routes/auth/token.utils.ts :: generateToken line 3-6 -->

The system SHALL sign a JWT containing `{ "user": { "id": <user_id> } }` using HS256, with an expiration of 60 days, using the `JWT_SECRET` environment variable (defaulting to `superSecret`).

---

#### Requirement: Demo user field on registration

<!-- Evidence: src/app/routes/auth/auth.controller.ts :: createUser line 16; src/app/routes/auth/auth.service.ts :: createUser line 67 -->

The system SHALL set the `demo` field to `false` for all users created through the registration endpoint, regardless of input.

---

#### Requirement: User uniqueness on email and username

<!-- Evidence: src/prisma/schema.prisma :: User.email @unique line 45; User.username @unique line 46; src/app/routes/auth/auth.service.ts :: checkUserUniqueness line 9-36 -->

The system SHALL enforce uniqueness of both `email` and `username` at the database level via Prisma `@unique` constraints, and additionally validate before creation in the service layer.

---

<!-- RISK [Medium]: The JWT secret defaults to the hardcoded string 'superSecret' when the JWT_SECRET environment variable is not set (src/app/routes/auth/auth.ts line 16; token.utils.ts line 4). This is a security risk in production deployments where the env var may be unset. -->

<!-- RISK [Low]: The updateUser service accepts any fields in userPayload and conditionally applies them (src/app/routes/auth/auth.service.ts line 151-177). No validation is performed on updated values — a user could update email to an already-taken value. -->

<!-- OPEN QUESTION: Should the auth module validate email format (e.g., regex) beyond blank-check? No such validation exists in code. | Owner: backend team -->

<!-- ZOMBIE CANDIDATE: src/app/routes/auth/user.model.ts — the User interface is defined but only used as a type cast in getCurrentUser (line 143). It includes fields (articles, favorites, followedBy, following, comments, demo) that are never returned by auth endpoints, suggesting it is a stale/draft model. -->

---

### Group: Field Inventory

<!-- Only fields that actually appear in the code. Every row MUST cite the
     code location where the field name was identified. -->

#### Entity / Resource: User (Prisma model)

<!-- Source: src/prisma/schema.prisma :: User model lines 43-56 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| id | Int | autoincrement | src/prisma/schema.prisma :: User.id line 44 |
| email | String | not enumerated in code | src/prisma/schema.prisma :: User.email line 45 |
| username | String | not enumerated in code | src/prisma/schema.prisma :: User.username line 46 |
| password | String | not enumerated in code | src/prisma/schema.prisma :: User.password line 47 |
| image | String? | default: `https://api.realworld.io/images/smiley-cyrus.jpeg` | src/prisma/schema.prisma :: User.image line 48 |
| bio | String? | not enumerated in code | src/prisma/schema.prisma :: User.bio line 49 |
| demo | Boolean | default: `false` | src/prisma/schema.prisma :: User.demo line 55 |

#### Entity / Resource: RegisterInput (input DTO)

<!-- Source: src/app/routes/auth/register-input.model.ts :: RegisterInput lines 1-8 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| email | string | not enumerated in code | src/app/routes/auth/register-input.model.ts line 2 |
| username | string | not enumerated in code | src/app/routes/auth/register-input.model.ts line 3 |
| password | string | not enumerated in code | src/app/routes/auth/register-input.model.ts line 4 |
| image | string? | not enumerated in code | src/app/routes/auth/register-input.model.ts line 5 |
| bio | string? | not enumerated in code | src/app/routes/auth/register-input.model.ts line 6 |
| demo | boolean? | not enumerated in code | src/app/routes/auth/register-input.model.ts line 7 |

#### Entity / Resource: RegisteredUser (output DTO)

<!-- Source: src/app/routes/auth/registered-user.model.ts :: RegisteredUser lines 1-8 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| id | number | not enumerated in code | src/app/routes/auth/registered-user.model.ts line 2 |
| email | string | not enumerated in code | src/app/routes/auth/registered-user.model.ts line 3 |
| username | string | not enumerated in code | src/app/routes/auth/registered-user.model.ts line 4 |
| bio | string \| null | not enumerated in code | src/app/routes/auth/registered-user.model.ts line 5 |
| image | string \| null | not enumerated in code | src/app/routes/auth/registered-user.model.ts line 6 |
| token | string | not enumerated in code | src/app/routes/auth/registered-user.model.ts line 7 |

#### Entity / Resource: User (service interface)

<!-- Source: src/app/routes/auth/user.model.ts :: User lines 1-17 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| id | number | not enumerated in code | src/app/routes/auth/user.model.ts line 5 |
| username | string | not enumerated in code | src/app/routes/auth/user.model.ts line 6 |
| email | string | not enumerated in code | src/app/routes/auth/user.model.ts line 7 |
| password | string | not enumerated in code | src/app/routes/auth/user.model.ts line 8 |
| bio | string \| null | not enumerated in code | src/app/routes/auth/user.model.ts line 9 |
| image | any \| null | not enumerated in code | src/app/routes/auth/user.model.ts line 10 |
| articles | Article[] | not enumerated in code | src/app/routes/auth/user.model.ts line 11 |
| favorites | Article[] | not enumerated in code | src/app/routes/auth/user.model.ts line 12 |
| followedBy | User[] | not enumerated in code | src/app/routes/auth/user.model.ts line 13 |
| following | User[] | not enumerated in code | src/app/routes/auth/user.model.ts line 14 |
| comments | Comment[] | not enumerated in code | src/app/routes/auth/user.model.ts line 15 |
| demo | boolean | not enumerated in code | src/app/routes/auth/user.model.ts line 16 |

#### Entity / Resource: JWT payload

<!-- Source: src/app/routes/auth/token.utils.ts :: generateToken line 3-6 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| user.id | number | not enumerated in code | src/app/routes/auth/token.utils.ts line 4 |
| expires | — | `60d` | src/app/routes/auth/token.utils.ts line 5 |

#### Entity / Resource: Express Request.auth

<!-- Source: src/app/routes/auth/user-request.d.ts :: Express.Request.auth lines 1-9 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| auth.user.id | number? | not enumerated in code | src/app/routes/auth/user-request.d.ts line 5 |
