# api-request-retries Specification

## Purpose
Defines when the v3 client sends a failed data request again and when it does not, so that a refusal shows at once and a passing failure still gets another chance.

## Requirements

### Requirement: A request the backend refused is not repeated
The system SHALL send a data request once when the backend answers it with a 4xx status, and the screen SHALL leave its loading state on that first answer.

#### Scenario: AC-1 A refused request is sent once
**Side:** FE-React
- **GIVEN** a screen that loads data and the backend answers its request with 403 Forbidden
- **WHEN** the screen loads
- **THEN** the request is sent exactly once
- **AND** the screen leaves its loading state without waiting for any repeat

### Requirement: A request that may pass later is repeated
The system MUST send a data request again, up to 3 more times, when it fails with no answer or with a 5xx status.

#### Scenario: AC-2 A server error is repeated
**Side:** FE-React
- **GIVEN** a screen that loads data, the backend answers its first request with 500 and the next one with the data
- **WHEN** the screen loads
- **THEN** the request is sent again
- **AND** the screen shows the data and no error message

#### Scenario: AC-3 A request with no answer is repeated
**Side:** FE-React
- **GIVEN** a screen that loads data, its first request fails with no answer (a network failure) and the next one is answered with the data
- **WHEN** the screen loads
- **THEN** the request is sent again
- **AND** the screen shows the data and no error message

### Requirement: A user whose role is refused part of a screen sees it stop loading at once
The system SHALL show a section whose data the backend refuses to the user as empty right after the refusal, with no loading indicator.

#### Scenario: AC-4 A Guest on Home does not wait
**Side:** FE-React
- **GIVEN** a signed-in user with no ERAS role (Guest), to whom the backend answers 403 for the key figures and the recent alerts
- **WHEN** they open Home
- **THEN** within 1 second the sections "Overview" and "Recent Alerts" show no loading indicator, no key figures, no alerts and no error message
