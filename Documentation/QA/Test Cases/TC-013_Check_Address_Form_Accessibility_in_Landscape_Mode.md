# TC-013 – Check Address Form Accessibility in Landscape Mode

| Field | Details |
|---|---|
| Test Case ID | TC-013 |
| Test Case Title | Check Address Form Accessibility in Landscape Mode |
| Module | Address Management |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that all fields in the Add Address form remain accessible when the Android device is rotated to landscape orientation.

## Preconditions

- The user is logged in to the Navch application.
- The Add Address form is open.

## Test Steps

| Step | Action |
|---|---|
| 1 | Open the Add Address form. |
| 2 | Rotate the Android emulator to landscape orientation. |
| 3 | Inspect the form layout. |
| 4 | Check whether all address fields are visible and accessible. |
| 5 | Attempt to scroll through the form to access fields that are not initially visible. |

## Test Data

- Application: Navch Android App
- Device Orientation: Landscape
- Form: Add Address

## Expected Result

The address form should adjust to landscape orientation and allow users to access all required fields.

## Actual Result

The form did not support scrolling properly in landscape mode, making some fields difficult or impossible to access.

## Related Bug

NAVCH-006

## Status

FAIL