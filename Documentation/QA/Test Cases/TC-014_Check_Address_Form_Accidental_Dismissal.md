# TC-014 – Check Whether the Address Form Closes When Tapping Outside

| Field | Details |
|---|---|
| Test Case ID | TC-014 |
| Test Case Title | Check Whether the Address Form Closes When Tapping Outside |
| Module | Address Management |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that the Add Address form does not close unexpectedly when the user taps outside the form and that entered information is not lost without warning.

## Preconditions

- The user is logged in to the Navch application.
- The Add Address form is open.

## Test Steps

| Step | Action |
|---|---|
| 1 | Open the Add Address form. |
| 2 | Enter some delivery address information. |
| 3 | Tap outside the form. |
| 4 | Observe whether the form closes. |
| 5 | Check whether the entered information is retained or lost. |

## Test Data

- Application: Navch Android App
- Form: Add Address
- Input: Partial delivery address information

## Expected Result

The form should not close unexpectedly without warning or confirmation. Any entered information should not be lost accidentally.

## Actual Result

The form closed when the user tapped outside it, causing the entered information to be lost.

## Related Bug

NAVCH-006

## Status

FAIL