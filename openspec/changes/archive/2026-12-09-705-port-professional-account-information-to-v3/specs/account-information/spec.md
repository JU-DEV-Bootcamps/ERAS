# Spec Delta

## REMOVED Requirements

### Requirement: The user menu opens Account & Information in v3
**Reason**: It kept the "ERAS Professional" out of the v3 page until the professional info section existed; this change adds that section and opens the page to every role.
**Migration**: Replaced by "The user menu opens Account & Information for every role in v3" (AC-1..AC-5). The tests of 704's AC-1, AC-2 and AC-20 are re-tagged to AC-1, AC-2 and AC-5; those of 704's AC-3 and AC-19 are rewritten as AC-3 and AC-4.

### Requirement: The user edits their own profile in v3
**Reason**: It offered Position to every role; v3 now keeps a professional's Position in the professional info section, as v2.
**Migration**: Replaced by "The user edits their own profile in v3, Position aside for professionals" (AC-17..AC-21). The tests of 704's AC-10..AC-13 are re-tagged to AC-17..AC-20.

## ADDED Requirements

### Requirement: The user menu opens Account & Information for every role in v3
The v3 user menu SHALL offer every signed-in user the option "Account and Information", which opens the page "Account & Information" with that title in the header.

#### Scenario: AC-1 Officer opens the page from the user menu
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Student Services Officer"
- **WHEN** they open the user menu and choose "Account and Information"
- **THEN** the page "Account & Information" opens and the header shows the title "Account & Information"

#### Scenario: AC-2 Administrator opens the page from the user menu
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Administrator"
- **WHEN** they open the user menu and choose "Account and Information"
- **THEN** the page "Account & Information" opens and the header shows the title "Account & Information"

#### Scenario: AC-3 A professional opens the page from the user menu
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Professional"
- **WHEN** they open the user menu and choose "Account and Information"
- **THEN** the page "Account & Information" opens and the header shows the title "Account & Information"

#### Scenario: AC-4 A professional opens the page by its address
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Professional"
- **WHEN** they open the address of the page "Account & Information" directly
- **THEN** the page "Account & Information" opens instead of the access denied page
- **AND** their profile is requested from the backend

#### Scenario: AC-5 A Guest opens the page as in v2
**Side:** FE-React
- **GIVEN** a signed-in user with no ERAS role (Guest)
- **WHEN** they open the user menu and choose "Account and Information"
- **THEN** the page "Account & Information" opens with the profile card and the summary panel

### Requirement: The user edits their own profile in v3, Position aside for professionals
The v3 page SHALL let the user change their Employee ID, Department, Phone, About and, unless their role is "ERAS Professional", Position in a form that shows name, email and role read-only, SHALL save them through the backend, and SHALL then show the saved values on the page.

#### Scenario: AC-17 Edit opens the form with the current values
**Side:** FE-React
- **GIVEN** a user with the role "ERAS Student Services Officer" whose profile card shows Employee ID "E-100" and whose Position is "Coordinator"
- **WHEN** the user chooses "Edit" in the profile card
- **THEN** a form shows Employee ID "E-100", Department, Phone, Position "Coordinator" and About as editable fields
- **AND** it shows name, email and role as fields that cannot be changed

#### Scenario: AC-18 Saved values are shown after saving
**Side:** FE-React
- **GIVEN** a user with the role "ERAS Student Services Officer" is editing their profile
- **WHEN** they change Department to "Academic Affairs" and Position to "Lead" and choose "Save"
- **THEN** the backend receives the new Department and Position
- **AND** the page returns to the profile card showing "Academic Affairs" and the summary panel showing Position "Lead"

#### Scenario: AC-19 Save is disabled while a required field is empty
**Side:** FE-React
- **GIVEN** the user is editing their profile
- **WHEN** they clear the Phone field
- **THEN** "Save" is disabled

#### Scenario: AC-20 A failed save keeps the form open
**Side:** FE-React
- **GIVEN** the user is editing their profile and the backend answers the save with an error
- **WHEN** they choose "Save"
- **THEN** the form shows "We couldn't save the profile."
- **AND** the form stays open with the typed values

#### Scenario: AC-21 A professional's profile form has no Position
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Professional"
- **WHEN** they choose "Edit" in the profile card
- **THEN** the form shows Employee ID, Department, Phone and About as editable fields and no Position field
- **AND** saving the form does not send a position value to the backend

### Requirement: The professional info section replaces the summary panel for professionals in v3
The v3 page SHALL show, to a user whose role is "ERAS Professional", the professional info section in place of the summary panel, with their Position, Faculty, Office Hours, Active Interventions, Subjects Taught and Courses Currently Teaching from the backend, and SHALL keep the summary panel and no professional info section for every other role.

#### Scenario: AC-6 A professional sees the professional info instead of the summary
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Professional" whose professional profile the backend returns with Position "Professor of Computer Science", Faculty "Engineering", Office Hours "Mon 9:00-11:00", Subjects Taught "Algorithms" and "Databases", the course "CS101" "Intro to Programming", and whose profile reports 7 active interventions
- **WHEN** they open the page "Account & Information"
- **THEN** the professional info section shows "Professor of Computer Science", "Engineering", "Mon 9:00-11:00", Active Interventions "7", the subjects "Algorithms" and "Databases", a course row "CS101" "Intro to Programming" and an "Edit" button
- **AND** the summary panel is not shown

#### Scenario: AC-7 An officer sees the summary and no professional info
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Student Services Officer"
- **WHEN** they open the page "Account & Information"
- **THEN** the summary panel is shown
- **AND** the professional info section is not shown and the professional profile is not requested from the backend

#### Scenario: AC-8 Empty professional info shows a placeholder
**Side:** FE-React
- **GIVEN** the backend returns a professional profile with no Position, no Faculty, no Office Hours, no subjects and no courses
- **WHEN** a user with the role "ERAS Professional" opens the page "Account & Information"
- **THEN** Position, Faculty and Office Hours show "—"
- **AND** no subject and no course row is shown

#### Scenario: AC-9 The professional info cannot be loaded
**Side:** FE-React
- **GIVEN** the backend answers the professional profile request with an error
- **WHEN** a user with the role "ERAS Professional" opens the page "Account & Information"
- **THEN** the professional info section shows "We couldn't load the professional information."
- **AND** no "Edit" button is shown in that section

### Requirement: The professional edits their professional info in v3
The v3 professional info section SHALL let a user whose role is "ERAS Professional" change their Position, Faculty, Office Hours, Subjects Taught and Courses in a form, with Faculty required and Active Interventions read-only, SHALL save them through the backend and SHALL then show the saved values in the section.

#### Scenario: AC-10 Edit opens the professional info form with the current values
**Side:** FE-React
- **GIVEN** the professional info section shows Faculty "Engineering", the subjects "Algorithms" and "Databases" and the course "CS101" "Intro to Programming"
- **WHEN** the professional chooses "Edit" in that section
- **THEN** a form shows Position, Faculty "Engineering", Office Hours, Subjects Taught "Algorithms, Databases" (comma separated) and Courses "CS101 - Intro to Programming" (one per line) as editable fields
- **AND** it offers no field to change Active Interventions

#### Scenario: AC-11 Saved professional info is shown after saving
**Side:** FE-React
- **GIVEN** the professional is editing the professional info section
- **WHEN** they change Faculty to "Science" and Subjects Taught to "Algorithms, Networks" and choose "Save"
- **THEN** the backend receives Faculty "Science" and the subjects "Algorithms" and "Networks"
- **AND** the section returns to view mode showing "Science" and the subjects "Algorithms" and "Networks"

#### Scenario: AC-12 Save is disabled while Faculty is empty
**Side:** FE-React
- **GIVEN** the professional is editing the professional info section
- **WHEN** they clear the Faculty field
- **THEN** "Save" is disabled

#### Scenario: AC-13 A failed save keeps the professional info form open
**Side:** FE-React
- **GIVEN** the professional is editing the professional info section and the backend answers the save with an error
- **WHEN** they choose "Save"
- **THEN** the form shows "Your professional information could not be saved. Please try again."
- **AND** the form stays open with the typed values

### Requirement: Cancelling a professional info edit with unsaved changes asks first in v3
The v3 professional info form SHALL close at once on "Cancel" when nothing changed, and SHALL ask "Unsaved changes" with "Discard changes" and "Keep editing" when something changed, closing only on "Discard changes".

#### Scenario: AC-14 Cancel without changes closes the professional info form
**Side:** FE-React
- **GIVEN** the professional is editing the professional info section and has changed nothing
- **WHEN** they choose "Cancel"
- **THEN** the section returns to view mode and no confirmation is asked

#### Scenario: AC-15 Discarding unsaved professional info changes
**Side:** FE-React
- **GIVEN** the professional is editing the professional info section and changed Office Hours to "Tue 14:00-16:00"
- **WHEN** they choose "Cancel" and then "Discard changes"
- **THEN** the section returns to view mode with the old Office Hours
- **AND** nothing is sent to the backend

#### Scenario: AC-16 Keeping the professional info edit
**Side:** FE-React
- **GIVEN** the professional is editing the professional info section and changed Office Hours to "Tue 14:00-16:00"
- **WHEN** they choose "Cancel" and then "Keep editing"
- **THEN** the form stays open with Office Hours "Tue 14:00-16:00"
