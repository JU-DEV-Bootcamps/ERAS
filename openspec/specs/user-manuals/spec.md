# user-manuals Specification

## Purpose
Lets any signed-in ERAS user find the available user manuals on a dedicated page and download the current version of each, while the manuals themselves are maintained by developers as reviewed files in the repository.

## Requirements

### Requirement: Sidebar entry to the User Manuals page
The system SHALL show a "User Manuals" item in the sidebar to every signed-in user, including users with no ERAS role (Guest), and SHALL highlight it while the User Manuals page is active.

#### Scenario: AC-1 Sidebar item opens the page
**Side:** FE
- **GIVEN** a signed-in user with the role "ERAS Professional"
- **WHEN** they select "User Manuals" in the sidebar
- **THEN** the User Manuals page opens
- **AND** the "User Manuals" item is highlighted as active

#### Scenario: AC-2 Guest sees the sidebar item
**Side:** FE
- **GIVEN** a signed-in user with no ERAS role (Guest)
- **WHEN** the sidebar is displayed
- **THEN** the "User Manuals" item is shown and opens the User Manuals page

### Requirement: List of available manuals
The system SHALL return to any signed-in user only the manuals that the repository declares as available, each with its title, language, version and file format, in alphabetical order by title, and the User Manuals page MUST show them.

#### Scenario: AC-4 Manuals are listed with their details
**Side:** FE
- **GIVEN** the list of manuals returns a PDF manual and an .odt manual
- **WHEN** a user opens the User Manuals page
- **THEN** both manuals are shown in the order received
- **AND** each item shows its title, language, version and file format ("PDF" or "ODT")

#### Scenario: AC-5 Empty state when there are no manuals
**Side:** FE
- **GIVEN** the list of manuals is empty
- **WHEN** a user opens the User Manuals page
- **THEN** the page shows an empty-state message and no list items

#### Scenario: AC-13 A failed list shows an error message
**Side:** FE
- **GIVEN** the request for the list of manuals fails
- **WHEN** a user opens the User Manuals page
- **THEN** the page shows an error message
- **AND** the page is not left blank

#### Scenario: AC-9 The API lists only the declared manuals in alphabetical order
**Side:** BE
- **GIVEN** the repository declares a PDF titled "Student Guide" and an .odt titled "Admin Guide"
- **WHEN** a signed-in user with no ERAS role (Guest) requests the list of manuals
- **THEN** the API responds 200 OK with "Admin Guide" first and "Student Guide" second
- **AND** each item carries its identifier, title, language, version and file format
- **AND** no file that is not declared is listed

#### Scenario: AC-8 Listing requires a signed-in user
**Side:** BE
- **GIVEN** a request with no valid sign-in token
- **WHEN** it asks for the list of manuals
- **THEN** the API responds 401 Unauthorized
- **AND** no manual information is returned

### Requirement: Download of a manual
The system SHALL let any signed-in user download a declared manual with one click, delivering the file as an attachment with the content type of its format and the file name declared for it, and MUST answer 404 for an identifier that is not declared.

#### Scenario: AC-6 Download the PDF manual
**Side:** FE
- **GIVEN** the User Manuals page lists the PDF manual
- **WHEN** the user clicks its download button
- **THEN** the PDF file is downloaded with the file name declared for the manual

#### Scenario: AC-7 Download the .odt manual
**Side:** FE
- **GIVEN** the User Manuals page lists the .odt manual
- **WHEN** the user clicks its download button
- **THEN** the .odt file is downloaded with the file name declared for the manual

#### Scenario: AC-10 The API delivers the PDF manual to any signed-in user
**Side:** BE
- **GIVEN** a declared PDF manual whose declared file name is "student-guide.pdf"
- **WHEN** a signed-in user with no ERAS role (Guest) requests its download
- **THEN** the API responds 200 OK with the file content and the content type "application/pdf"
- **AND** the response is an attachment named "student-guide.pdf"

#### Scenario: AC-14 The API delivers the .odt manual with its content type
**Side:** BE
- **GIVEN** a declared .odt manual whose declared file name is "admin-guide.odt"
- **WHEN** a signed-in user with the role "ERAS Professional" requests its download
- **THEN** the API responds 200 OK with the file content and the content type "application/vnd.oasis.opendocument.text"
- **AND** the response is an attachment named "admin-guide.odt"

#### Scenario: AC-11 Download requires a signed-in user
**Side:** BE
- **GIVEN** a request with no valid sign-in token
- **WHEN** it asks to download a manual
- **THEN** the API responds 401 Unauthorized
- **AND** no file content is returned

#### Scenario: AC-12 An undeclared manual identifier is not found
**Side:** BE
- **GIVEN** no manual is declared with the identifier "does-not-exist"
- **WHEN** a signed-in user requests the download of "does-not-exist"
- **THEN** the API responds 404 Not Found
- **AND** no file content is returned

### Requirement: Manuals are read-only and managed in the repository
The system SHALL expose manuals read-only: it MUST NOT accept creating, replacing, changing or deleting a manual through the API, MUST keep rejecting any upload of attachments typed as manuals, and MUST require developer review for any change to the manuals folder.

#### Scenario: AC-15 No write operation exists for manuals
**Side:** BE
- **GIVEN** the list and download addresses of the manuals
- **WHEN** a signed-in user sends a POST, PUT, PATCH or DELETE request to them
- **THEN** the API responds 405 Method Not Allowed
- **AND** no manual is created, changed or removed

#### Scenario: AC-16 An attachment upload typed as manuals is rejected
**Side:** BE
- **GIVEN** the generic attachment upload
- **WHEN** a file is uploaded with the entity type "Manuals"
- **THEN** the upload is rejected with 400 Bad Request
- **AND** nothing is stored

#### Scenario: AC-20 Changes to the manuals folder require developer review
**Side:** BE
- **GIVEN** the manuals folder at the root of the main ERAS repository and its review rules
- **WHEN** the manuals folder is checked for a required reviewer
- **THEN** a developers group is required as owner of every file in it
- **AND** a change to a file in it cannot be merged without that group's approval

### Requirement: Manual files are validated on every pull request
The system SHALL validate in the pipeline of every pull request that each declared manual has its file, that every file in the manuals folder, other than its manifest and its README, is declared, that each file is of the declared type by its content and not only by its extension, and that no file exceeds the maximum size, and MUST fail the pipeline otherwise.

#### Scenario: AC-17 A declared manual without its file fails the validation
**Side:** BE
- **GIVEN** a manual declared with the file name "student-guide.pdf" and no such file in the manuals folder
- **WHEN** the manuals validation runs
- **THEN** the validation fails and names "student-guide.pdf"

#### Scenario: AC-21 A file that is not declared fails the validation
**Side:** BE
- **GIVEN** a file "extra.pdf" in the manuals folder that no manual declares
- **WHEN** the manuals validation runs
- **THEN** the validation fails and names "extra.pdf"

#### Scenario: AC-18 A file whose content does not match its declared type fails the validation
**Side:** BE
- **GIVEN** a manual declared as PDF whose file content is not a PDF
- **WHEN** the manuals validation runs
- **THEN** the validation fails and names the file
- **AND** a correct extension alone does not make it pass

#### Scenario: AC-19 A file over the maximum size fails the validation
**Side:** BE
- **GIVEN** a declared manual whose file is larger than the maximum size of 10 MB
- **WHEN** the manuals validation runs
- **THEN** the validation fails and names the file

#### Scenario: AC-14 The README is not reported as an undeclared file
**Side:** BE
- **GIVEN** a manuals folder whose manifest declares every file except "README.md", and a file "README.md" in it
- **WHEN** the manuals validation runs
- **THEN** the validation passes
- **AND** no problem names "README.md"

### Requirement: Each manuals failure has its own error code
The system SHALL answer a failed list or download of manuals with a stable error code that tells apart a missing manifest, an invalid manifest, a declared file missing from the folder and a manual that is not declared, and MUST NOT put a file path or a stack trace in the response.

#### Scenario: AC-1 A missing manifest is reported on the list
**Side:** BE
- **GIVEN** the manuals folder has no manifest
- **WHEN** a signed-in user requests the list of manuals
- **THEN** the API responds 500 with the error code "manuals_manifest_missing"
- **AND** no manual information is returned

#### Scenario: AC-2 An invalid manifest is reported on the list
**Side:** BE
- **GIVEN** the manifest declares a manual "student-guide" with the unknown format "docx"
- **WHEN** a signed-in user requests the list of manuals
- **THEN** the API responds 500 with the error code "manuals_manifest_invalid"
- **AND** no manual information is returned

#### Scenario: AC-3 A declared file missing from the folder is reported on the download
**Side:** BE
- **GIVEN** the manifest declares the manual "manual-de-usuario-eras-v2-pdf" with the file "manual-de-usuario-eras-v2.pdf" and that file is not in the manuals folder
- **WHEN** a signed-in user requests the download of "manual-de-usuario-eras-v2-pdf"
- **THEN** the API responds 500 with the error code "manuals_file_missing"
- **AND** no file content is returned

#### Scenario: AC-4 An undeclared manual is reported with its own code
**Side:** BE
- **GIVEN** no manual is declared with the identifier "does-not-exist"
- **WHEN** a signed-in user requests the download of "does-not-exist"
- **THEN** the API responds 404 Not Found with the error code "manuals_not_found"
- **AND** no file content is returned

#### Scenario: AC-5 The response does not expose internal details
**Side:** BE
- **GIVEN** the manifest declares the manual "manual-de-usuario-eras-v2-pdf" with a file that is not in the manuals folder
- **WHEN** a signed-in user requests the download of "manual-de-usuario-eras-v2-pdf"
- **THEN** the response body contains no file path and no folder path
- **AND** the response body contains no stack trace

#### Scenario: AC-22 One invalid manifest entry fails the download of every manual
**Side:** BE
- **GIVEN** the manifest declares a valid manual "manual-de-usuario-eras-v2-pdf" and a manual "student-guide" with the unknown format "docx"
- **WHEN** a signed-in user requests the download of "manual-de-usuario-eras-v2-pdf"
- **THEN** the API responds 500 with the error code "manuals_manifest_invalid"
- **AND** no file content is returned

### Requirement: Each manuals failure is logged on the server
The system SHALL write to the server log, for every failure of a list or download of manuals, an entry that names the manual and the problem: the requested identifier for a manual that is not declared, or the manifest when the manifest as a whole is the cause.

#### Scenario: AC-6 A missing file is logged with the manual and the file
**Side:** BE
- **GIVEN** the manifest declares the manual "manual-de-usuario-eras-v2-pdf" with the file "manual-de-usuario-eras-v2.pdf" and that file is not in the manuals folder
- **WHEN** a signed-in user requests the download of "manual-de-usuario-eras-v2-pdf"
- **THEN** the server log has an entry that names "manual-de-usuario-eras-v2-pdf" and "manual-de-usuario-eras-v2.pdf"
- **AND** the entry says that the file is missing

#### Scenario: AC-7 An invalid manifest entry is logged with the manual and the problem
**Side:** BE
- **GIVEN** the manifest declares a manual "student-guide" with the unknown format "docx"
- **WHEN** a signed-in user requests the list of manuals
- **THEN** the server log has an entry that names "student-guide"
- **AND** the entry says that the format "docx" is not supported

#### Scenario: AC-24 A manual that is not declared is logged with its identifier
**Side:** BE
- **GIVEN** no manual is declared with the identifier "does-not-exist"
- **WHEN** a signed-in user requests the download of "does-not-exist"
- **THEN** the server log has an entry that names "does-not-exist"
- **AND** the entry says that no manual is declared with that identifier

### Requirement: The page shows a specific message for each failure
The User Manuals page SHALL show a different message for each error code of a failed list or download, and the generic message when the failure carries no known code.

#### Scenario: AC-8 A missing manifest shows its message on the list
**Side:** FE
- **GIVEN** the request for the list of manuals fails with the error code "manuals_manifest_missing"
- **WHEN** a user opens the User Manuals page
- **THEN** the page shows "The list of user manuals is not available right now. Please contact support."

#### Scenario: AC-9 An invalid manifest shows its message on the list
**Side:** FE
- **GIVEN** the request for the list of manuals fails with the error code "manuals_manifest_invalid"
- **WHEN** a user opens the User Manuals page
- **THEN** the page shows "The list of user manuals is set up incorrectly. Please contact support."

#### Scenario: AC-10 A missing file shows its message on the download
**Side:** FE
- **GIVEN** the User Manuals page lists a manual and its download fails with the error code "manuals_file_missing"
- **WHEN** the user clicks its download button
- **THEN** the page shows "The file of this manual is not available right now. Please contact support."
- **AND** no file is downloaded

#### Scenario: AC-11 A manual that no longer exists shows its message on the download
**Side:** FE
- **GIVEN** the User Manuals page lists a manual and its download fails with the error code "manuals_not_found"
- **WHEN** the user clicks its download button
- **THEN** the page shows "This manual no longer exists. Reload the page to see the current manuals."
- **AND** no file is downloaded

#### Scenario: AC-12 A failure without a known code shows the generic message
**Side:** FE
- **GIVEN** the request for the list of manuals fails with no error code
- **WHEN** a user opens the User Manuals page
- **THEN** the page shows "Could not load the user manuals. Please try again later."

#### Scenario: AC-23 A later successful download clears the error message
**Side:** FE
- **GIVEN** the page shows the message of a failed download of one manual
- **WHEN** the user downloads another manual and the download succeeds
- **THEN** the error message is no longer shown
- **AND** the other manual's file is downloaded

### Requirement: The manuals folder explains how to change manuals locally
The system SHALL provide in the manuals folder a README that guides a developer, step by step, to add or change a manual locally without rebuilding, whether the backend runs in the Docker stack or outside it, and that tells which error code of the page each missed step causes.

#### Scenario: AC-13 The README guides the local workflow step by step
**Side:** BE
- **GIVEN** the manuals folder at the root of the main ERAS repository
- **WHEN** its README is read
- **THEN** it gives numbered steps to add or change a manual, and it explains the manifest fields, the supported file types ("pdf" and "odt") and the 10 MB limit
- **AND** it states that the folder is mounted read-only in the backend so edits appear without a rebuild, and that "docker compose up" is only needed after the mount itself changes, and says to run it once if the stack was started before the manuals mount was added
- **AND** it gives numbered steps to run the backend outside Docker by setting "UserManuals:Path" to the manuals folder with user-secrets, which are not versioned, says that a variable set in a terminal does not reach the Visual Studio debugger, gives the environment variable "UserManuals__Path" as an alternative for a run from a shell, and warns not to commit a personal path in a shared settings file
- **AND** it explains how to validate the folder with the user manuals tests

#### Scenario: AC-25 The README explains each error code of the page
**Side:** BE
- **GIVEN** the manuals folder at the root of the main ERAS repository
- **WHEN** its README is read
- **THEN** it lists the error codes "manuals_manifest_missing", "manuals_manifest_invalid", "manuals_file_missing" and "manuals_not_found"
- **AND** for each code it gives the probable cause and what to do, including, for "manuals_manifest_missing", that the folder is not mounted (no "docker compose up" after the mount was added) or that "UserManuals__Path" is not set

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
