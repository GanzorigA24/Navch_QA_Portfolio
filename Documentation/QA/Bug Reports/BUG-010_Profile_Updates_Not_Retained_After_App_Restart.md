# BUG-010 – Profile Updates Not Retained After App Restart

| Field | Details |
|---|---|
| Bug ID | BUG-010 |
| Title | Profile Updates Not Retained After App Restart |
| Severity | High |
| Priority | High |
| Module | User Profile / Data Persistence |
| Application | Navch Android App |
| Testing Type | Manual Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Status | Open |

## Description

Updated profile information is not reliably retained. After restarting the application, the previous profile information appears instead of the updated information.

## Preconditions

- The user is logged in.
- The profile section is accessible.

## Steps to Reproduce

| Step | Action |
|---|---|
| 1 | Open the profile section. |
| 2 | Update the user's profile information. |
| 3 | Save the changes. |
| 4 | Close the application completely. |
| 5 | Reopen the application. |
| 6 | Open the profile section. |
| 7 | Check the displayed information. |

## Expected Result

The updated profile information should remain saved and displayed after restarting the application.

## Actual Result

The previous profile information appears after restarting the application instead of the updated information.

## Impact

Users may lose profile changes and may need to update their information again.

## Related Test Cases

- TC-019 – Update User Profile Information
- TC-020 – Verify Profile Information After App Restart