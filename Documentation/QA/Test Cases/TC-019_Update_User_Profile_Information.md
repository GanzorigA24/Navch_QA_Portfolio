# TC-019 – Update User Profile Information

| Field | Details |
|---|---|
| Test Case ID | TC-019 |
| Test Case Title | Update User Profile Information |
| Module | User Profile |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that users can update their profile information and that the application saves the changes correctly.

## Preconditions

- The user is logged in to the Navch application.
- The profile section is accessible.

## Test Steps

| Step | Action |
|---|---|
| 1 | Open the profile section. |
| 2 | Select an editable profile field. |
| 3 | Enter updated profile information. |
| 4 | Save the changes. |
| 5 | Check whether the updated information is displayed. |

## Test Data

- Application: Navch Android App
- Section: User Profile
- Input: Updated profile information

## Expected Result

The application should successfully save the updated profile information and display the new values in the user's profile.

## Actual Result

Profile updates were not reliably retained. The previously saved information returned after the application was restarted.

## Related Bug

NAVCH-010

## Status

FAIL