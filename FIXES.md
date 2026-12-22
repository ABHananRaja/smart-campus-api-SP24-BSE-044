# Fixes

## Bug 1: App did not start
- File: src/models/ServiceRequest.js
- Why it happened: A comma was missing after the `priority` field, causing a syntax error.
- Fix: Added the comma.

## Bug 2: Students could use admin routes
- File: src/middleware/auth.js
- Why it happened: `requireAdmin` used `=` (assignment) instead of `===`, so the check always passed.
- Fix: Compared with `===`.

## Bug 3: Status steps could be skipped
- File: src/utils/workflow.js
- Why it happened: Any later status was accepted (`next > current`).
- Fix: Only the next status is allowed (`next === current + 1`).

## Bug 4: Any user could view any request
- File: src/routes/requests.js
- Why it happened: `GET /:id` had no ownership check.
- Fix: Added the `isOwnerOrAdmin` check, returning 403.

## Bug 5: Wrong unresolved statistics
- File: src/routes/requests.js
- Why it happened: Only `Resolved` was excluded, so `Closed` requests were counted.
- Fix: Match only `Submitted`, `Assigned` and `In Progress`.

## Bug 6: Password hash in responses
- File: src/models/User.js
- Why it happened: The whole user document, including `password`, was sent as JSON.
- Fix: Added a `toJSON` transform that removes `password`.

## Bug 7: Stack traces and wrong error codes
- File: src/middleware/errorHandler.js
- Why it happened: The handler sent `err.stack`, and invalid ids or values returned 500.
- Fix: Removed the stack, and return 400 for invalid input, 409 for duplicates and a generic 500 message.

## Warning: Duplicate schema index
- File: src/models/User.js
- Why it happened: The email index was declared by both `unique: true` and `userSchema.index()`.
- Fix: Removed the extra `userSchema.index()` call.
