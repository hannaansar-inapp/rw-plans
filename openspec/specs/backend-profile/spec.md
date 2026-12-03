# Baseline: profile

<!-- Current-state baseline generated on 2026-12-03.
     Derived exclusively from source code. Every field below references the
     code location where it was identified.
     Baseline confidence: High
     Reason: All routes, service, model, and utility files read end-to-end.
             The profile module is small and self-contained. -->

## EXISTING Requirements

---

### Group: API & Entry Points

#### Requirement: GET /api/profiles/:username returns a user profile

<!-- Evidence: src/app/routes/profile/profile.controller.ts :: router.get('/profiles/:username') line 14 -->

The system SHALL accept a GET request to `/api/profiles/:username` and return the profile object for the user with the given username. Uses `auth.optional` so it works with or without authentication.

##### Scenario: Existing user profile

- GIVEN a user with username `johndoe` exists
- WHEN a GET request is sent to `/api/profiles/johndoe`
- THEN the response body contains `{ "profile": { "username": "johndoe", "bio": ..., "image": ..., "following": ... } }`

##### Scenario: Non-existent user profile

- GIVEN no user with the given username exists
- WHEN a GET request is sent to that username
- THEN the response status is 404
<!-- Evidence: src/app/routes/profile/profile.service.ts :: getProfile line 15-17 -->

##### Scenario: Following status for authenticated user

- GIVEN the requesting user (id 123) follows the profile user
- WHEN a GET request is sent with a valid JWT
- THEN `profile.following` is `true`

##### Scenario: Following status for unauthenticated user

- WHEN a GET request is sent without authentication
- THEN `profile.following` is `false`
<!-- Evidence: src/app/routes/profile/profile.utils.ts :: profileMapper line 8-10 -->

---

#### Requirement: POST /api/profiles/:username/follow follows a user

<!-- Evidence: src/app/routes/profile/profile.controller.ts :: router.post('/profiles/:username/follow') line 34 -->

The system SHALL accept a POST request to `/api/profiles/:username/follow` with a valid JWT, add the requesting user to the target user's `followedBy` relation, and return the updated profile with `following: true`.

##### Scenario: Successful follow

- GIVEN the target user exists and the requesting user has a valid JWT
- WHEN a POST request is sent to follow
- THEN the response contains the profile with `following: true`
<!-- Evidence: src/app/routes/profile/profile.service.ts :: followUser line 22-40 -->

---

#### Requirement: DELETE /api/profiles/:username/follow unfollows a user

<!-- Evidence: src/app/routes/profile/profile.controller.ts :: router.delete('/profiles/:username/follow') line 54 -->

The system SHALL accept a DELETE request to `/api/profiles/:username/follow` with a valid JWT, remove the requesting user from the target user's `followedBy` relation, and return the updated profile with `following: false`.

##### Scenario: Successful unfollow

- GIVEN the target user exists and the requesting user is following them
- WHEN a DELETE request is sent to unfollow
- THEN the response contains the profile with `following: false`
<!-- Evidence: src/app/routes/profile/profile.service.ts :: unfollowUser line 42-60 -->

---

### Group: Business Rules

#### Requirement: Profile mapper output shape

<!-- Evidence: src/app/routes/profile/profile.utils.ts :: profileMapper lines 4-11 -->

The system SHALL transform a User database record into a Profile object via the profile mapper, producing: `username`, `bio`, `image`, and `following` — a boolean computed by checking whether the requesting user's ID appears in the target user's `followedBy` array. When no authenticated user ID is provided, `following` is always `false`.

##### Scenario: User is being followed

- GIVEN the requesting user's ID (123) is in the target user's followedBy array
- WHEN profileMapper is called with id 123
- THEN `following` is `true`

##### Scenario: User is not being followed

- GIVEN the requesting user's ID (123) is NOT in the followedBy array
- WHEN profileMapper is called with id 123
- THEN `following` is `false`

##### Scenario: Unauthenticated request

- WHEN profileMapper is called with `id` as `undefined`
- THEN `following` is `false`

---

#### Requirement: Follow uses Prisma connect

<!-- Evidence: src/app/routes/profile/profile.service.ts :: followUser line 28-31 -->

The system SHALL implement following by using Prisma's `connect` operation on the `followedBy` relation, which adds the requesting user's ID to the self-referential `UserFollows` relation.

---

#### Requirement: Unfollow uses Prisma disconnect

<!-- Evidence: src/app/routes/profile/profile.service.ts :: unfollowUser line 49-51 -->

The system SHALL implement unfollowing by using Prisma's `disconnect` operation on the `followedBy` relation.

---

<!-- RISK [Low]: The followUser service does not guard against a user following themselves. If a POST request is sent to `/api/profiles/:username/follow` where `:username` is the requesting user's own username, the Prisma connect would add the user to their own followedBy list. No self-follow check exists in code. -->

<!-- ZOMBIE CANDIDATE: The Profile interface (src/app/routes/profile/profile.model.ts) declares bio and image as non-nullable `string`, but the Prisma schema defines them as nullable `String?`. The profileMapper returns the raw nullable values, which could be `null` at runtime — the TypeScript interface is inaccurate. -->

---

### Group: Field Inventory

<!-- Only fields that actually appear in the code. Every row MUST cite the
     code location where the field name was identified. -->

#### Entity / Resource: Profile (TypeScript interface)

<!-- Source: src/app/routes/profile/profile.model.ts :: Profile lines 1-6 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| username | string | not enumerated in code | src/app/routes/profile/profile.model.ts line 2 |
| bio | string | not enumerated in code | src/app/routes/profile/profile.model.ts line 3 |
| image | string | not enumerated in code | src/app/routes/profile/profile.model.ts line 4 |
| following | boolean | not enumerated in code | src/app/routes/profile/profile.model.ts line 5 |

#### Entity / Resource: MappedProfile (actual API output via profileMapper)

<!-- Source: src/app/routes/profile/profile.utils.ts :: profileMapper lines 4-11 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| username | string | not enumerated in code | src/app/routes/profile/profile.utils.ts line 5 |
| bio | string \| null | not enumerated in code | src/app/routes/profile/profile.utils.ts line 6 |
| image | string \| null | not enumerated in code | src/app/routes/profile/profile.utils.ts line 7 |
| following | boolean | not enumerated in code | src/app/routes/profile/profile.utils.ts line 8-10 |
