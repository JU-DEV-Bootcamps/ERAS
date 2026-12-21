# Spec Delta

## ADDED Requirements

### Requirement: Cosmic Latte read errors hide the stack trace
The system SHALL answer an unreadable response from Cosmic Latte, on the endpoints that list polls and poll names, with status 400 in the Problem Details format with a fixed message and a `traceId`, and MUST NOT put a stack trace or an exception message in the response.

#### Scenario: AC-1 Listing polls with an unreadable Cosmic Latte response
**Side:** BE
- **GIVEN** a signed-in "ERAS Administrator" and Cosmic Latte answers the polls request with a body that cannot be read
- **WHEN** they list the Cosmic Latte polls
- **THEN** the API responds 400 with the content type `application/problem+json`, the detail "Error deserializing response from Cosmic Latte API" and a `traceId`
- **AND** the body contains no stack trace line, no exception type and no `detailed` member

#### Scenario: AC-2 Listing poll names with an unreadable Cosmic Latte response
**Side:** BE
- **GIVEN** a signed-in "ERAS Administrator" and Cosmic Latte answers the poll names request with a body that cannot be read
- **WHEN** they list the Cosmic Latte poll names
- **THEN** the API responds 400 with the content type `application/problem+json`, the detail "Error deserializing response from Cosmic Latte API" and a `traceId`
- **AND** the body contains no stack trace line, no exception type and no `detailed` member

### Requirement: Report errors hide internal details
The system SHALL answer an unexpected failure of the reports for top students, poll average, poll count, risk count and the count summary with the generic 500 Problem Details error, and SHALL answer a missing evaluation with 400 and a friendly message. No report error MUST carry an exception message or an exception type name.

#### Scenario: AC-3 A report that fails unexpectedly returns the generic error
**Side:** BE
- **GIVEN** a signed-in "ERAS Administrator" and the data store fails with the message "23505: duplicate key value violates unique constraint" while a report is computed
- **WHEN** they request each of the reports for top students, poll average, poll count and risk count
- **THEN** each response is 500 with the content type `application/problem+json`, the detail "An internal error has occurred. Please contact your administrator." and a `traceId`
- **AND** no response contains the text "23505", "Failed:" or an exception type name

#### Scenario: AC-4 A poll average for a missing evaluation returns a friendly 400
**Side:** BE
- **GIVEN** a signed-in "ERAS Administrator" and no evaluation with the id 5
- **WHEN** they request the poll average of a poll for the evaluation 5
- **THEN** the API responds 400 with the content type `application/problem+json`, the detail "Evaluation with ID 5 not found." and a `traceId`
- **AND** the detail does not contain "Failed:", "Exception of type" or "Eras.Error"

#### Scenario: AC-5 The report count summary hides a failure
**Side:** BE
- **GIVEN** a signed-in "ERAS Administrator" and the data store fails with the message "connection refused at db:5432" while the count summary is computed
- **WHEN** they request the report count summary
- **THEN** the API responds 500 with the content type `application/problem+json`, the detail "An internal error has occurred. Please contact your administrator." and a `traceId`
- **AND** the response does not contain the text "connection refused at db:5432"

### Requirement: Import errors shown to the user hide internal details
The system SHALL store and return, for a failed import job and for each failed student of an import, a fixed message the user can read, or the friendly message of a known business error, and MUST NOT store or return the exception text. The system SHALL log the full exception.

#### Scenario: AC-6 A failed import job shows a fixed message
**Side:** BE
- **GIVEN** an import job whose processing fails with the message "No such host is known. (cosmic.example:443)"
- **WHEN** the import job is processed
- **THEN** the job is stored as failed with the error message "The import failed. Please try again or contact your administrator."
- **AND** the stored error message does not contain "cosmic.example" or an exception type name
- **AND** the server log has an entry with the full exception

#### Scenario: AC-7 A failed student of an import shows a fixed message
**Side:** BE
- **GIVEN** an import job in which saving one student's answers fails with the message "23505: duplicate key value violates unique constraint"
- **WHEN** that student of the import job is processed
- **THEN** that student's result has the error message "Could not save this student's answers."
- **AND** the error message does not contain "23505" or an exception type name

#### Scenario: AC-8 A business error of an import keeps its friendly message
**Side:** BE
- **GIVEN** an import job in which one student fails with a known business error whose friendly message is "Student not found"
- **WHEN** that student of the import job is processed
- **THEN** that student's result has the error message "Student not found"
- **AND** it does not contain "Exception of type"

### Requirement: Endpoint-built errors pass on business messages only
The system SHALL put in the detail of an error that an endpoint builds from a caught exception only the friendly message of a known business error. Any other exception caught there SHALL become the generic 500 Problem Details error, without its message.

#### Scenario: AC-9 An unexpected error during an attachment upload returns the generic error
**Side:** BE
- **GIVEN** a signed-in "ERAS Administrator", an existing intervention, and the storage fails with an unexpected error whose message is "Cannot access a disposed object"
- **WHEN** they upload an attachment to that intervention
- **THEN** the API responds 500 with the content type `application/problem+json`, the detail "An internal error has occurred. Please contact your administrator." and a `traceId`
- **AND** the body does not contain "disposed"

#### Scenario: AC-10 An unexpected error while creating a feature flag returns the generic error
**Side:** BE
- **GIVEN** a signed-in "ERAS Administrator" and the data store fails with an unexpected error whose message is "The connection was closed"
- **WHEN** they create a feature flag named "beta-reports"
- **THEN** the API responds 500 with the detail "An internal error has occurred. Please contact your administrator." and a `traceId`
- **AND** the body does not contain "connection was closed"

#### Scenario: AC-11 An unexpected argument error during a Cosmic Latte import returns the generic error
**Side:** BE
- **GIVEN** a signed-in "ERAS Administrator" and the import processing fails with a framework argument error whose message is "Value cannot be null. (Parameter 'source')"
- **WHEN** they start the import of an evaluation from Cosmic Latte
- **THEN** the API responds 500 with the detail "An internal error has occurred. Please contact your administrator." and a `traceId`
- **AND** the body does not contain "Parameter 'source'"

#### Scenario: AC-13 A timed-out assessment update returns the generic error
**Side:** BE
- **GIVEN** a signed-in "ERAS Student Services Officer", an existing assessment, and the data store times out with a cancellation whose message is "A task was canceled."
- **WHEN** they update the assessment
- **THEN** the API responds 500 with the content type `application/problem+json`, the detail "An internal error has occurred. Please contact your administrator." and a `traceId`
- **AND** the body does not contain "A task was canceled"

### Requirement: Validation messages of assessment updates are plain text
The system SHALL answer a validation failure of an assessment or intervention update with status 409 and a detail that lists only the validation messages, without a severity label, a property path or a `$` character.

#### Scenario: AC-12 An invalid assessment status update lists plain messages
**Side:** BE
- **GIVEN** a signed-in "ERAS Student Services Officer" and an existing assessment
- **WHEN** they update the assessment with a status that fails validation
- **THEN** the API responds 409 with the content type `application/problem+json` and a detail that contains the validation message
- **AND** the detail does not contain "Severity", "$" or "Error updating assessment"
