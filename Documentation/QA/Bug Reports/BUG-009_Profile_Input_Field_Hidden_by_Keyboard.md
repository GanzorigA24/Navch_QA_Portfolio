# BUG-009 – Profile Input Field Hidden by Keyboard

| Field | Details |
|---|---|
| Bug ID | BUG-009 |
| Title | Profile Input Field Hidden by Keyboard |
| Severity | Medium |
| Priority | Medium |
| Module | User Profile / User Interface |
| Application | Navch Android App |
| Testing Type | Manual Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Status | Open |

## Description

When the user selects a profile input field, the keyboard covers the field and makes it difficult to view or edit the information.

## Preconditions

- The user is logged in.
- The profile section is accessible.

## Steps to Reproduce

| Step | Action |
|---|---|
| 1 | Open the profile section. |
| 2 | Select an editable input field. |
| 3 | Allow the keyboard to appear. |
| 4 | Check the visibility of the selected field. |

## Expected Result

The application should adjust its layout when the keyboard appears so that the selected input field remains visible.

## Actual Result

The keyboard covers the profile input field.

## Impact

Users may have difficulty entering or updating their profile information.

## Related Test Cases

- TC-018 – Check Profile Field Visibility When Keyboard Is Open