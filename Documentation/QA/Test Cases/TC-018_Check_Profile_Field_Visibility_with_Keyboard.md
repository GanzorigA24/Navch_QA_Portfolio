# TC-018 – Check Profile Field Visibility When the Keyboard Is Open

| Field | Details |
|---|---|
| Test Case ID | TC-018 |
| Test Case Title | Check Profile Field Visibility When the Keyboard Is Open |
| Module | User Profile |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that profile input fields remain visible and accessible when the Android keyboard appears during profile editing.

## Preconditions

- The user is logged in to the Navch application.
- The profile section is accessible.

## Test Steps

| Step | Action |
|---|---|
| 1 | Open the profile section. |
| 2 | Select an editable profile input field. |
| 3 | Allow the Android keyboard to appear. |
| 4 | Check whether the selected input field remains visible. |
| 5 | Observe whether the field can be viewed and edited while the keyboard is open. |

## Test Data

- Application: Navch Android App
- Section: User Profile
- Input: Editable profile field

## Expected Result

The application should adjust its layout when the keyboard appears so that profile input fields remain visible and accessible.

## Actual Result

The keyboard covered the profile input field, making it difficult to view and edit.

## Related Bug

NAVCH-009

## Status

FAIL