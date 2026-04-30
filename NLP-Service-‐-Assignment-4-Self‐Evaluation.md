
# NLP Service – Assignment 4 Self-Evaluation

No peer review feedback was received from the reviewing group prior to the submission deadline. As an alternative, a self-evaluation of the NLP service was conducted using SonarLint and the identified issues were addressed.

## SonarLint Findings

| Rule | File | Description |
|---|---|---|
| python:S1244 | test_domain.py, test_integration.py | Floating point equality checks using == directly against float values |
| python:S3776 | service.py | Cognitive complexity of interpret() method was 18, above the allowed threshold of 15 |
| python:S8415 | routes.py | HTTP exceptions with status codes 503 and 404 not documented in route responses parameter |
| python:S8410 | routes.py | FastAPI dependency injection not using Annotated type hint style |

## Changes Made

- Updated all float equality assertions in test_domain.py and test_integration.py to use pytest.approx()
- Extracted _resolve_facility_names() from interpret() in service.py to reduce cognitive complexity
- Added responses parameter to route decorators in routes.py to document 503 and 404 responses
- S8410 noted but not addressed as it requires broader refactor of dependency injection pattern

## Branch

All changes committed to: https://github.com/mcPrefect/CS4135_Facility_Booking_Backend/tree/nlp-service-sonar-fixes

## Test Results

All 48 tests confirmed passing after changes applied.