# app-shell Specification

## Purpose
Defines the frame around every screen of ERAS v3: the side menu and which entries each role sees, the header with the current screen's title and the signed-in user, the user menu with "Log out", and how the frame adapts to small and large screens.

## Requirements

### Requirement: The side menu lists the screens the user may open
The system SHALL show a side menu with the ERAS logo and one entry per screen that v3 has, each entry only for the roles that may open that screen, and SHALL open the screen when the user picks its entry.

#### Scenario: AC-1 An ERAS role sees its entries
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Student Services Officer"
- **WHEN** they open Home
- **THEN** the side menu shows the ERAS logo and the entry "Home"
- **AND** it shows no entry for a screen v3 does not have yet, such as "Students" or "Reports"

#### Scenario: AC-2 Picking an entry opens its screen
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Professional" on "Page not found"
- **WHEN** they pick the entry "Home" in the side menu
- **THEN** Home is shown at "/home"
- **AND** the entry "Home" is marked as the current one

#### Scenario: AC-3 A Guest does not see Home in the side menu
**Side:** FE-React
- **GIVEN** a signed-in user with no ERAS role (Guest)
- **WHEN** they open Home
- **THEN** the side menu shows the ERAS logo
- **AND** it shows no entry "Home"

### Requirement: The header shows the screen and the signed-in user
The system SHALL show in the header the title of the current screen, and, on a screen 768px wide or wider, the signed-in user's first and last name and their ERAS role, or "Guest" for a user with no ERAS role.

#### Scenario: AC-4 Title, name and role in the header
**Side:** FE-React
- **GIVEN** the signed-in user "Ana Torres" with the role "ERAS Student Services Officer" on a 1280px wide screen
- **WHEN** they open Home
- **THEN** the header shows the title "Home", the name "Ana Torres" and the role "ERAS Student Services Officer"

#### Scenario: AC-5 A Guest is named Guest
**Side:** FE-React
- **GIVEN** the signed-in user "Luis Rojas" with no ERAS role on a 1280px wide screen
- **WHEN** they open Home
- **THEN** the header shows the name "Luis Rojas" and the role "Guest"

### Requirement: The user menu lets every user log out
The system SHALL show in the header a user menu that, when opened, shows the signed-in user's name and role and "Log out", and SHALL end the session when the user chooses "Log out".

#### Scenario: AC-6 Log out from the user menu
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Professional" on Home
- **WHEN** they open the user menu and choose "Log out"
- **THEN** their session ends

#### Scenario: AC-7 Home has no Log out of its own
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Administrator"
- **WHEN** they open Home
- **THEN** "Log out" is not shown outside the user menu

### Requirement: The side menu stays beside the content on a large screen
The system SHALL show the side menu beside the page content, always visible, and no menu button in the header, on a screen 768px wide or wider.

#### Scenario: AC-8 Side menu beside the content on a wide screen
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Administrator" on a 1280px wide screen
- **WHEN** they open Home
- **THEN** the side menu is visible beside the page content
- **AND** the header shows no menu button

### Requirement: The shell gives the content the whole width on a small screen
The system SHALL, on a screen narrower than 768px, hide the side menu, show a menu button in the header that opens the side menu over the content, close the menu when the user picks an entry or taps outside it, and show in the header only the menu button, the title and the user menu.

#### Scenario: AC-9 Compact header and hidden side menu on a phone
**Side:** FE-React
- **GIVEN** the signed-in user "Ana Torres" with the role "ERAS Administrator" on a 375px wide screen
- **WHEN** they open Home
- **THEN** the side menu is not visible and the page content uses the full width
- **AND** the header shows the menu button, the title "Home" and the user menu, and not the text "Ana Torres" or "ERAS Administrator"

#### Scenario: AC-10 The menu button opens the side menu over the content
**Side:** FE-React
- **GIVEN** a signed-in user on a 375px wide screen with the side menu hidden
- **WHEN** they press the menu button
- **THEN** the side menu is shown over the page content

#### Scenario: AC-11 Picking an entry closes the side menu
**Side:** FE-React
- **GIVEN** a signed-in user with the role "ERAS Professional" on a 375px wide screen, on "Page not found", with the side menu open
- **WHEN** they pick the entry "Home"
- **THEN** Home is shown
- **AND** the side menu is closed

#### Scenario: AC-12 Tapping outside closes the side menu
**Side:** FE-React
- **GIVEN** a signed-in user on a 375px wide screen with the side menu open
- **WHEN** they tap outside the side menu
- **THEN** the side menu is closed
- **AND** the screen they were on is unchanged
