# TC-020 – Verify Profile Information After Restarting the App

| Field | Details |
|---|---|
| Test Case ID | TC-020 |
| Test Case Title | Verify Profile Information After Restarting the App |
| Module | User Profile |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that updated user profile information remains saved and is displayed correctly after the Navch application is completely closed and restarted.

## Preconditions

- The user is logged in to the Navch application.
- The user has updated their profile information.

## Test Steps

| Step | Action |
|---|---|
| 1 | Open the profile section. |
| 2 | Update the user's profile information. |
| 3 | Save the changes. |
| 4 | Close the Navch application completely. |
| 5 | Reopen the application. |
| 6 | Open the profile section. |
| 7 | Check whether the updated information is displayed. |

## Test Data

- Application: Navch Android App
- Section: User Profile
- Input: Updated profile information

## Expected Result

The updated profile information should remain saved and be displayed correctly after restarting the application.

## Actual Result

The previously saved profile information was displayed instead of the updated information after restarting the application.

## Related Bug

NAVCH-010

## Status

FAIL