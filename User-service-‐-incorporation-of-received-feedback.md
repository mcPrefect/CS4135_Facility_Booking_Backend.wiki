Overview

An evaluation of the User Service identified several issues related to concurrency handling, error consistency, authorization correctness, performance, and testing coverage.

1. Duplicate Email Handling (Concurrency Safety)

Issue
The registration logic performed a findByEmail(...) check before saving a user. However, this approach is not safe under concurrent requests, as multiple requests may pass the check and violate the database's unique constraint.

Improvement

- Retained the pre-check for a better user experience
- Added exception handling for database constraint violations
- Returned a controlled 409 Conflict response instead of a server error


2. Centralised Error Handling

Issue
Error handling was partially implemented at the controller level, which could lead to duplicated implementation.

Improvement

- Introduced a global exception handler using @ControllerAdvice
- Standardised responses for:
- Authentication failures (401 Unauthorized)
- Validation errors (400 Bad Request)
- Conflict errors (409 Conflict)



3. Authorization Configuration Fix

Issue
A misconfiguration (hasRole('STUFF')) caused valid staff users to fail authorization checks.

Improvement

- Corrected the role to hasRole('STAFF')


4. JWT Secret Handling

Issue
The JWT implementation relies on raw UTF-8 bytes for the secret key. While internally consistent, security depends on the quality of the configured secret.

Improvement (Design Enhancement)

- Documented requirements for the secret:
    - Sufficient length
    - High entropy
Ensured no weak default values are used in deployment


5. Event Publishing Performance

Issue
A retry mechanism using Thread.sleep() was executed on the request thread during registration. This can significantly increase latency if RabbitMQ is unavailable.

Improvement (Design Enhancement)

- Identified need for:
    - Asynchronous event publishing
    - Non-blocking retry strategies (e.g., outbox pattern)


6. Testing Coverage Improvements

Issue
Test coverage was minimal, with only basic context-loading tests present.

Improvement
Additional test scenarios were identified:

Registration:
- Duplicate email conflict
- Validation failures
Login:
- Invalid credentials (401 response)
Authorization:
- Role-based access control
- Failure scenarios:
- Messaging failure handling

Code changes can be found in this commit message: https://github.com/mcPrefect/CS4135_Facility_Booking_Backend/commit/42d82df2d71a628b6e5819e8764de85b7566672b
