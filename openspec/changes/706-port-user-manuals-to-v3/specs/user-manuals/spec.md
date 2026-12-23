# Spec Delta

## ADDED Requirements

### Requirement: The v3 side menu offers User Manuals to every signed-in user
The v3 side menu SHALL show the entry "User Manuals" to every signed-in user, including a user with no ERAS role (Guest), SHALL open the page "User Manuals" from it with that title in the header, and SHALL highlight the entry while the page is open, leaving the other entries as they are.

#### Scenario: AC-1 A professional opens the page from the side menu
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Professional"
- **WHEN** they select "User Manuals" in the side menu
- **THEN** the page "User Manuals" opens and the header shows the title "User Manuals"
- **AND** the "User Manuals" entry is highlighted as active

#### Scenario: AC-2 A Guest sees only the User Manuals entry
**Side:** FE-React
- **GIVEN** a signed-in user with no ERAS role (Guest)
- **WHEN** the side menu is displayed
- **THEN** the "User Manuals" entry is shown and opens the page "User Manuals"
- **AND** the "Home" entry is not shown

#### Scenario: AC-3 The other entries keep their order
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Student Services Officer"
- **WHEN** the side menu is displayed
- **THEN** it shows "Home" and then "User Manuals"
- **AND** "Home" is not highlighted while the page "User Manuals" is open

### Requirement: The v3 page lists the available manuals
The v3 page "User Manuals" SHALL list the manuals the backend returns, in the order received, each with its title, language, version and file format, and SHALL show an empty-state message when there are none and an error message, never the empty state, when the list cannot be loaded.

#### Scenario: AC-4 Manuals are listed with their details
**Side:** FE-React
- **GIVEN** the list of manuals returns the PDF manual "Admin Guide" with the language "en" and the version "1.0", and the ODT manual "Student Guide" with the language "es" and the version "2.1"
- **WHEN** a user opens the page "User Manuals"
- **THEN** "Admin Guide" is shown first and "Student Guide" second
- **AND** each item shows its title, its file format ("PDF" or "ODT"), its language code as returned ("en" or "es"), its version and a download button

#### Scenario: AC-5 Empty state when there are no manuals
**Side:** FE-React
- **GIVEN** the list of manuals is empty
- **WHEN** a user opens the page "User Manuals"
- **THEN** the page shows "No user manuals are available yet."
- **AND** no list item is shown

#### Scenario: AC-6 A failed list shows an error message
**Side:** FE-React
- **GIVEN** the request for the list of manuals fails with a server error that carries no error code
- **WHEN** a user opens the page "User Manuals"
- **THEN** the page shows "Could not load the user manuals. Please try again later."
- **AND** the empty-state message is not shown

### Requirement: The v3 page downloads a manual with one click
The v3 page "User Manuals" SHALL download a manual when the user clicks its download button, saving the file under the file name declared for the manual, and SHALL request it through the authenticated backend call with the user's token, never through a public file address.

#### Scenario: AC-7 Download the PDF manual
**Side:** FE-React
- **GIVEN** the page lists the PDF manual "Admin Guide" whose declared file name is "admin-guide.pdf"
- **WHEN** the user clicks its download button
- **THEN** the file is saved with the name "admin-guide.pdf"
- **AND** the request carries the user's bearer token

#### Scenario: AC-8 Download the ODT manual
**Side:** FE-React
- **GIVEN** the page lists the ODT manual "Student Guide" whose declared file name is "student-guide.odt"
- **WHEN** the user clicks its download button
- **THEN** the file is saved with the name "student-guide.odt"

### Requirement: The v3 page shows a specific message for each failure
The v3 page "User Manuals" SHALL show a different message for each error code of a failed list or download, and the generic message when the failure carries no known code.

#### Scenario: AC-9 A missing manifest shows its message on the list
**Side:** FE-React
- **GIVEN** the request for the list of manuals fails with the error code "manuals_manifest_missing"
- **WHEN** a user opens the page "User Manuals"
- **THEN** the page shows "The list of user manuals is not available right now. Please contact support."

#### Scenario: AC-10 An invalid manifest shows its message on the list
**Side:** FE-React
- **GIVEN** the request for the list of manuals fails with the error code "manuals_manifest_invalid"
- **WHEN** a user opens the page "User Manuals"
- **THEN** the page shows "The list of user manuals is set up incorrectly. Please contact support."

#### Scenario: AC-11 A missing file shows its message on the download
**Side:** FE-React
- **GIVEN** the page lists a manual and its download fails with the error code "manuals_file_missing"
- **WHEN** the user clicks its download button
- **THEN** the page shows "The file of this manual is not available right now. Please contact support."
- **AND** no file is saved

#### Scenario: AC-12 A manual that no longer exists shows its message on the download
**Side:** FE-React
- **GIVEN** the page lists a manual and its download fails with the error code "manuals_not_found"
- **WHEN** the user clicks its download button
- **THEN** the page shows "This manual no longer exists. Reload the page to see the current manuals."
- **AND** no file is saved
- **AND** the list stays on screen

#### Scenario: AC-13 A failed download without a known code shows the generic message
**Side:** FE-React
- **GIVEN** the page lists a manual and its download fails with a server error that carries no error code
- **WHEN** the user clicks its download button
- **THEN** the page shows "Could not load the user manuals. Please try again later."
- **AND** no file is saved

#### Scenario: AC-14 A later successful download clears the error message
**Side:** FE-React
- **GIVEN** the page shows the message of a failed download of one manual
- **WHEN** the user downloads another manual and the download succeeds
- **THEN** the error message is no longer shown
- **AND** the other manual's file is saved
