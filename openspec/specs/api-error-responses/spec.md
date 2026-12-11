# api-error-responses Specification

## Purpose
Every error the ERAS API returns follows one standard format, Problem Details (RFC 9457), with a trace id that leads to the server log and no internal details, so the web clients handle errors in one place and show the user a clear message.

## Requirements

### Requirement: Errors use the Problem Details format
The system SHALL answer every error response (status 400 to 599) of the API with the content type `application/problem+json` and a body that carries a title, the status, a detail and a `traceId`.

#### Scenario: AC-1 A business rule error returns Problem Details
**Side:** BE
- **GIVEN** an "ERAS Student Services Officer" and an existing evaluation named "Main"
- **WHEN** they create another evaluation named "Main"
- **THEN** the API responds 400 with the content type `application/problem+json`
- **AND** the body has the status 400, a title, the detail "Evaluation with Name Main already exists" and a `traceId`

#### Scenario: AC-2 An unknown resource returns Problem Details
**Side:** BE
- **GIVEN** a signed-in "ERAS Administrator" and no student with the id 999999
- **WHEN** they request the student 999999
- **THEN** the API responds 404 with the content type `application/problem+json`
- **AND** the body has the status 404, a title, a detail that says the student was not found and a `traceId`

#### Scenario: AC-3 A request without a token returns Problem Details
**Side:** BE
- **GIVEN** a request with no bearer token
- **WHEN** it calls a protected endpoint
- **THEN** the API responds 401 with the content type `application/problem+json`
- **AND** the body has the status 401, a title and a `traceId`

#### Scenario: AC-4 A denied role returns Problem Details
**Side:** BE
- **GIVEN** a signed-in user with the role "ERAS Professional"
- **WHEN** they request the list of all assessments, which is reserved to "ERAS Administrator"
- **THEN** the API responds 403 with the content type `application/problem+json`
- **AND** the body has the status 403, the detail "You do not have permission to access this resource." and a `traceId`

#### Scenario: AC-5 A conflict built by an endpoint returns Problem Details
**Side:** BE
- **GIVEN** a signed-in "ERAS Administrator" and an existing feature flag named "dark-mode"
- **WHEN** they create another feature flag named "dark-mode"
- **THEN** the API responds 409 with the content type `application/problem+json`
- **AND** the body has the status 409, a title, the detail "Feature flag dark-mode already exists." and a `traceId`

#### Scenario: AC-12 Every error of every endpoint returns Problem Details
**Side:** BE
- **GIVEN** the inventory of every API endpoint and every error response each one can return, including those built inside an endpoint
- **WHEN** each of those errors is produced
- **THEN** every response has the content type `application/problem+json`, the status of the error, a title and a `traceId`
- **AND** no response of status 500 carries an exception message

### Requirement: Validation errors list the messages per field
The system SHALL answer a request that fails input validation with status 400 in the Problem Details format, with an `errors` member that lists the messages for each invalid field.

#### Scenario: AC-6 An invalid request lists the errors per field
**Side:** BE
- **GIVEN** a signed-in "ERAS Administrator"
- **WHEN** they send a request with a required field missing
- **THEN** the API responds 400 with the content type `application/problem+json`
- **AND** the body has an `errors` member that names the missing field with its message, and a `traceId`

### Requirement: Unexpected errors hide internal details
The system SHALL answer an unexpected error with status 500 in the Problem Details format, with a generic title and detail, and MUST NOT put a stack trace, an exception type, an exception message, a file path or a SQL statement in the response. The system SHALL log the full exception with the same `traceId`.

#### Scenario: AC-7 An unexpected error returns a generic message
**Side:** BE
- **GIVEN** an endpoint whose processing throws an unexpected exception with the message "connection refused at db:5432"
- **WHEN** a client calls it
- **THEN** the API responds 500 with the content type `application/problem+json` and the detail "An internal error has occurred. Please contact your administrator."
- **AND** the body contains no stack trace, no exception type and not the text "connection refused at db:5432"
- **AND** the server log has an entry with the full exception and the same `traceId` as the response

### Requirement: Error codes survive the format
The system SHALL keep the stable error code of an error that has one, as a `code` member of the Problem Details body.

#### Scenario: AC-8 A user manuals error keeps its code
**Side:** BE
- **GIVEN** a signed-in user and no manual declared with the identifier "missing-manual"
- **WHEN** they download the manual "missing-manual"
- **THEN** the API responds 404 with the content type `application/problem+json`
- **AND** the body has the `code` "manuals_not_found" and the detail "This user manual does not exist."

### Requirement: Web clients show the message of a Problem Details error
The system SHALL show the user the detail of a Problem Details error response, and SHALL show the screen's default error message when the response has no detail.

#### Scenario: AC-9 ERAS-FE shows the error detail
**Side:** FE
- **GIVEN** a screen of ERAS-FE that shows the API message when a save fails
- **WHEN** the API answers with a Problem Details body whose detail is "Evaluation with Name Main already exists"
- **THEN** the user sees "Evaluation with Name Main already exists"

#### Scenario: AC-10 ERAS-FE falls back to the default message
**Side:** FE
- **GIVEN** a screen of ERAS-FE that shows the API message when a save fails
- **WHEN** the API answers with a Problem Details body that has no detail
- **THEN** the user sees the screen's default error message

### Requirement: The React client reads the Problem Details format
The system SHALL turn a Problem Details error response into the React client's single API error with the status of the response, the detail as its message and the messages of `errors` as its validation errors, and SHALL keep showing the screen's own translated text to the user.

#### Scenario: AC-11 ERAS-FE-React reads a Problem Details error
**Side:** FE-React
- **GIVEN** a request of ERAS-FE-React to the API
- **WHEN** the API answers 400 with a Problem Details body whose detail is "Evaluation with Name Main already exists" and whose `errors` lists "Name is required" for the field "Name"
- **THEN** the client's API error has the status 400, the message "Evaluation with Name Main already exists" and the validation error "Name is required"
- **AND** the screen keeps showing its own translated error text, never the response body
