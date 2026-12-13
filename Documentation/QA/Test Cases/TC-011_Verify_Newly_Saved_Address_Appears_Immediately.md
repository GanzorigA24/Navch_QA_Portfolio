# TC-011 – Verify Newly Saved Address Appears Immediately

| Field | Details |
|---|---|
| Test Case ID | TC-011 |
| Test Case Title | Verify Newly Saved Address Appears Immediately |
| Module | Address Management |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that a newly saved delivery address appears immediately in the address list without requiring the user to leave and reopen the address management section.

## Preconditions

- The user is logged in to the Navch application.
- The address management section is accessible.

## Test Steps

| Step | Action |
|---|---|
| 1 | Open the address management section. |
| 2 | Select the option to add a new delivery address. |
| 3 | Enter all required address information. |
| 4 | Select the Save button. |
| 5 | Check the address list immediately after saving. |
| 6 | Observe whether the newly saved address appears in the list. |

## Test Data

- Application: Navch Android App
- Address: New delivery address with the required information

## Expected Result

The newly saved delivery address should appear immediately in the address list after the save operation is completed.

## Actual Result

The newly saved address did not appear immediately after saving. It became visible only after navigating away from the address management section and reopening it.

## Related Bug

NAVCH-004

## Status

FAIL