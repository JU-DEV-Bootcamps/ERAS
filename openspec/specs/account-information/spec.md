# account-information Specification

## Purpose
Defines which panels the account information page shows for each role, how the professional info section loads and saves its data, and which fields the profile edit form offers.

## Requirements

### Requirement: The professional info section replaces the summary panel for professionals
The page MUST show the professional info section in place of the profile summary panel for the ERAS Professional role, and MUST show the profile summary panel and no professional info section for every other role.

#### Scenario: AC-10 Professional sees professional info instead of the summary
**Side:** FE
- **GIVEN** a signed-in user with the role "ERAS Professional"
- **WHEN** they open the account information page
- **THEN** the professional info section is shown in the place of the profile summary panel
- **AND** the profile summary panel is not shown

#### Scenario: AC-11 Officer sees the summary and no professional info
**Side:** FE
- **GIVEN** a signed-in user with the role "ERAS Student Services Officer"
- **WHEN** they open the account information page
- **THEN** the profile summary panel is shown
- **AND** the professional info section is not shown

### Requirement: The professional info section shows and saves the professional profile from the backend
The professional info section MUST display the values returned by the backend and MUST save the values the professional submits through the backend.

#### Scenario: AC-12 Professional info shows the saved values
**Side:** FE
- **GIVEN** the backend returns a professional profile with faculty "Engineering" and office hours "Mon 9:00-11:00"
- **WHEN** the professional opens the account information page
- **THEN** the professional info section shows "Engineering" as faculty and "Mon 9:00-11:00" as office hours

#### Scenario: AC-19 Active interventions are shown read-only
**Side:** FE
- **GIVEN** a professional whose account reports 7 active interventions
- **WHEN** they open the account information page
- **THEN** the professional info section shows "Active Interventions" with the value 7
- **AND** no input is offered to change that value

#### Scenario: AC-13 Saved professional info is shown after saving
**Side:** FE
- **GIVEN** a professional is editing the professional info section
- **WHEN** they change faculty to "Science" and save with all required fields filled
- **THEN** the section returns to view mode showing "Science" as faculty

#### Scenario: AC-14 Failed save keeps the form open with the typed values
**Side:** FE
- **GIVEN** a professional is editing the professional info section and the backend answers with an error
- **WHEN** they save
- **THEN** an error message is shown
- **AND** the form stays open with the typed values

### Requirement: Position is edited only in the professional info section for professionals
The profile edit form MUST NOT show the Position field to an ERAS Professional, and MUST NOT send a position change when the professional saves it. For every other role the profile edit form MUST keep the Position field.

#### Scenario: AC-15 Professional's profile edit form has no Position field
**Side:** FE
- **GIVEN** a signed-in user with the role "ERAS Professional"
- **WHEN** they open the profile edit form
- **THEN** no Position field is shown
- **AND** saving the form does not send a position value

#### Scenario: AC-16 Officer's profile edit form keeps the Position field
**Side:** FE
- **GIVEN** a signed-in user with the role "ERAS Student Services Officer"
- **WHEN** they open the profile edit form
- **THEN** a Position field is shown with their current position

### Requirement: The profile card shows the user's own profile in v3
The v3 page SHALL show in a profile card the signed-in user's own initials avatar, full name, email, Employee ID, Department, Phone, Role and About, as the backend returns them, and an "Edit" button to a user with an ERAS role.

#### Scenario: AC-4 The profile card shows the saved profile
**Side:** FE-React
- **GIVEN** the backend returns the profile of "Ana Rojas", email "ana.rojas@jala.university", Employee ID "E-100", Department "Student Services", Phone "70000000", role "ERAS Student Services Officer" and About "Tutor since 2020"
- **WHEN** she opens the page "Account & Information"
- **THEN** the profile card shows an avatar with the initials "AR" and an online status dot, "Ana Rojas", "ana.rojas@jala.university", "E-100", "Student Services", "70000000", "ERAS Student Services Officer", "Tutor since 2020" and an "Edit" button

#### Scenario: AC-22 A Guest sees the profile card without Edit
**Side:** FE-React
- **GIVEN** a signed-in user with no ERAS role (Guest), whose profile the backend returns
- **WHEN** they open the page "Account & Information"
- **THEN** the profile card shows their profile
- **AND** no "Edit" button is shown

#### Scenario: AC-5 The Administrator's role is shown as such
**Side:** FE-React
- **GIVEN** the backend returns a profile with the role "ERAS Administrator"
- **WHEN** the user opens the page "Account & Information"
- **THEN** the profile card shows "ERAS Administrator" as Role

#### Scenario: AC-6 Empty fields show a placeholder
**Side:** FE-React
- **GIVEN** the backend returns a profile with no Employee ID, no Department, no Phone, no Position and no About
- **WHEN** the user opens the page "Account & Information"
- **THEN** each of those fields shows "—", in the profile card and in the summary panel

#### Scenario: AC-7 The profile cannot be loaded
**Side:** FE-React
- **GIVEN** the backend answers the profile request with an error
- **WHEN** the user opens the page "Account & Information"
- **THEN** the profile card shows "We couldn't load the profile information."
- **AND** no "Edit" button is shown

### Requirement: The v3 page brings the stored profile up to date before showing it
The v3 page SHALL ask the backend, once each time it opens, to bring the user's stored profile up to date with their sign-in (name, email, role) before it reads the profile, and SHALL read the profile even when that request fails, as v2 does at sign-in.

#### Scenario: AC-21 A user new to ERAS sees their profile
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Student Services Officer" whose profile the backend only has after the update request
- **WHEN** they open the page "Account & Information"
- **THEN** the update request is sent before the profile is read
- **AND** the profile card shows their profile instead of the load error

### Requirement: The summary panel shows the position and the active work in v3
The v3 page SHALL show, for every role but "ERAS Professional", a summary panel with the user's Position, their Active assessments and their Active interventions, each count written as "<n> Ongoing", from the profile the backend returns.

#### Scenario: AC-8 The summary panel shows position and counts
**Side:** FE-React
- **GIVEN** the backend returns a profile with Position "Coordinator", 3 active assessments and 5 active interventions
- **WHEN** a user with the role "ERAS Student Services Officer" opens the page "Account & Information"
- **THEN** the summary panel shows Position "Coordinator", Active assessments "3 Ongoing" and Active interventions "5 Ongoing"

#### Scenario: AC-9 Missing counts are shown as zero
**Side:** FE-React
- **GIVEN** the backend returns a profile without active assessment or active intervention counts
- **WHEN** the user opens the page "Account & Information"
- **THEN** the summary panel shows Active assessments "0 Ongoing" and Active interventions "0 Ongoing"

### Requirement: Cancelling an edit with unsaved changes asks first in v3
The v3 profile edit form SHALL close at once on "Cancel" when nothing changed, and SHALL ask "Unsaved changes" with "Discard changes" and "Keep editing" when something changed, closing only on "Discard changes".

#### Scenario: AC-14 Cancel without changes closes the form
**Side:** FE-React
- **GIVEN** the user is editing their profile and has changed nothing
- **WHEN** they choose "Cancel"
- **THEN** the page returns to the profile card and no confirmation is asked

#### Scenario: AC-15 Discarding unsaved changes
**Side:** FE-React
- **GIVEN** the user is editing their profile and changed Phone to "71111111"
- **WHEN** they choose "Cancel" and then "Discard changes"
- **THEN** the page returns to the profile card with the old Phone
- **AND** nothing is sent to the backend

#### Scenario: AC-16 Keeping the edit
**Side:** FE-React
- **GIVEN** the user is editing their profile and changed Phone to "71111111"
- **WHEN** they choose "Cancel" and then "Keep editing"
- **THEN** the form stays open with Phone "71111111"

### Requirement: The v3 page stacks its panels on a narrow screen
The v3 page SHALL show the profile card and the right panel side by side on a wide screen and one above the other on a narrow screen.

#### Scenario: AC-17 Two columns on a wide screen
**Side:** FE-React
- **GIVEN** a screen 1280 pixels wide
- **WHEN** the user opens the page "Account & Information"
- **THEN** the profile card is shown to the left of the summary panel

#### Scenario: AC-18 One column on a narrow screen
**Side:** FE-React
- **GIVEN** a screen 390 pixels wide
- **WHEN** the user opens the page "Account & Information"
- **THEN** the profile card is shown above the summary panel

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
