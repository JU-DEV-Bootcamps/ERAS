# home-overview Specification

## Purpose
Defines what the Home screen shows to a signed-in user of ERAS: the key figures of the current period, when they were last updated, the most recent student alerts and the connected services, which role sees each part, and how Home lays out on small and large screens.

## Requirements

### Requirement: Home opens for each ERAS role
The system SHALL show Home, the first screen after sign-in, to a user with the role "ERAS Administrator", "ERAS Student Services Officer" or "ERAS Professional".

#### Scenario: AC-1 Administrator opens Home
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Administrator"
- **WHEN** they open Home
- **THEN** they see the sections "Overview", "Recent Alerts" and "Connected Services"

#### Scenario: AC-2 Officer opens Home
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Student Services Officer"
- **WHEN** they open Home
- **THEN** they see the sections "Overview", "Recent Alerts" and "Connected Services"

#### Scenario: AC-3 Professional opens Home
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Professional"
- **WHEN** they open Home
- **THEN** they see the sections "Overview" and "Recent Alerts"

### Requirement: Home has the address /home
The system SHALL show Home at the address "/home" and SHALL send a signed-in user who opens the root address "/" to "/home".

#### Scenario: AC-18 The root address leads to Home
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Student Services Officer"
- **WHEN** they open "/"
- **THEN** the address becomes "/home"
- **AND** they see Home with its section "Overview"

### Requirement: A user with no ERAS role opens Home without its data
The system SHALL show Home to a signed-in user with no ERAS role (Guest), as v2 does, with the sections "Overview" and "Recent Alerts" empty and no error message when the backend refuses them that data, and SHALL let them log out from Home.

#### Scenario: AC-4 Guest opens Home without data
**Side:** FE-React
- **GIVEN** a signed-in user with no ERAS role (Guest), to whom the backend refuses the key figures and the recent alerts
- **WHEN** they open Home
- **THEN** they see the sections "Overview" and "Recent Alerts" with no key figures, no alerts and no error message
- **AND** they do not see the section "Connected Services"

#### Scenario: AC-19 Guest logs out from Home
**Side:** FE-React
- **GIVEN** a signed-in user with no ERAS role (Guest) on Home
- **WHEN** they choose "Log out"
- **THEN** their session ends

### Requirement: Overview shows the key figures of the period
The system SHALL show in the Overview three figures, "Number of Students", "Polls Answered" and "Evaluations", each with its value, its percentage change against the previous period and an arrow up for zero or more or down for less than zero.

#### Scenario: AC-5 Key figures with their change
**Side:** FE-React
- **GIVEN** 120 students with a change of 12.5, 340 polls answered with a change of 3 and 45 evaluations with a change of 0
- **WHEN** the user opens Home
- **THEN** the Overview shows "Number of Students" 120 with "12.5%" and an up arrow, "Polls Answered" 340 with "3%" and an up arrow, and "Evaluations" 45 with "0%" and an up arrow

#### Scenario: AC-6 A negative change points down without its sign
**Side:** FE-React
- **GIVEN** 80 polls answered with a change of -4.2
- **WHEN** the user opens Home
- **THEN** "Polls Answered" shows 80 with "4.2%" and a down arrow

#### Scenario: AC-7 Each figure explains itself
**Side:** FE-React
- **GIVEN** the Overview is shown
- **WHEN** the user points at or focuses the title "Number of Students"
- **THEN** they see "Number of students enrolled during the current 6-month period, compared to the same period last cycle."

### Requirement: Overview tells when its figures were last updated
The system SHALL show next to the Overview title when its figures were loaded: "Just Now" under 10 seconds, "<n>s ago" under a minute, "<n>m ago" under an hour, and the time of day after that.

#### Scenario: AC-8 Figures just loaded
**Side:** FE-React
- **GIVEN** the key figures were loaded 3 seconds ago
- **WHEN** the user looks at the Overview
- **THEN** it shows "Last Updated: Just Now"

### Requirement: Recent Alerts lists the five most recent alerts
The system SHALL show in Recent Alerts the 5 most recent student alerts, each with student id, student name, risk level, category, date and status, the risk level and the status as colored labels.

#### Scenario: AC-9 Five most recent alerts
**Side:** FE-React
- **GIVEN** 8 recent alerts, the most recent of the student "Ana Torres" with risk level "High", category "Academic" and status "Completed"
- **WHEN** the user opens Home
- **THEN** Recent Alerts shows 5 alerts, the first with the student id, "Ana Torres", "High", "Academic", its date and "Completed"

#### Scenario: AC-10 Status names are readable
**Side:** FE-React
- **GIVEN** a recent alert with status "InProgress" and another with no known status
- **WHEN** the user opens Home
- **THEN** the first shows the status "In Progress" and the second "New"

#### Scenario: AC-11 No recent alerts
**Side:** FE-React
- **GIVEN** there are no recent alerts
- **WHEN** the user opens Home
- **THEN** Recent Alerts shows a message that there are no recent alerts instead of an empty list

#### Scenario: AC-12 View All
**Side:** FE-React
- **GIVEN** Recent Alerts is shown
- **WHEN** the user looks for the full list of alerts
- **THEN** Recent Alerts shows a link "View All" to `/recent-alerts`, the address of the Recent Alerts page

### Requirement: Connected Services shows the user's services and whether they work
The system SHALL show to an Administrator or Officer, in Connected Services, each service configuration of the signed-in user with its name, service provider, creator and an "ACTIVE" or "INACTIVE" label from a live check of the service.

#### Scenario: AC-13 Active and inactive services
**Side:** FE-React
- **GIVEN** a user with the role "ERAS Student Services Officer" who owns the configuration "Main" of the provider "Cosmic Latte", whose check succeeds, and "Backup", whose check fails
- **WHEN** they open Home
- **THEN** Connected Services shows "Main" with "Service: Cosmic Latte", its creator and "ACTIVE"
- **AND** "Backup" with "INACTIVE"

#### Scenario: AC-14 Professional and Connected Services
**Side:** FE-React
- **GIVEN** a user with the role "ERAS Professional", whom the backend does not allow to read service configurations
- **WHEN** they open Home
- **THEN** Home shows no Connected Services section
- **AND** Home does not ask the backend for service configurations

### Requirement: A failed section does not break Home
The system SHALL show an error message in a Home section whose data cannot be loaded, and keep showing the other sections.

#### Scenario: AC-15 Key figures cannot be loaded
**Side:** FE-React
- **GIVEN** the key figures cannot be loaded and the recent alerts can
- **WHEN** the user opens Home
- **THEN** the Overview shows an error message instead of the figures
- **AND** Recent Alerts still shows the alerts

### Requirement: Home fits small and large screens
The system SHALL show Home in one column without horizontal scroll on a screen narrower than 768px, and in three columns, with Recent Alerts spanning two, on a screen 768px wide or wider.

#### Scenario: AC-16 One column on a phone
**Side:** FE-React
- **GIVEN** a signed-in user on a 375px wide screen
- **WHEN** they open Home
- **THEN** the three key figures are one below the other, followed by Recent Alerts and Connected Services
- **AND** the page has no horizontal scroll

#### Scenario: AC-17 Three columns on a wide screen
**Side:** FE-React
- **GIVEN** a signed-in user on a 1280px wide screen
- **WHEN** they open Home
- **THEN** the three key figures are side by side in one row
- **AND** Recent Alerts spans two of the three columns
