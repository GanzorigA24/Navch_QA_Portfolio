# TC-010 – Add a New Delivery Address

| Field | Details |
|---|---|
| Test Case ID | TC-010 |
| Test Case Title | Add a New Delivery Address |
| Module | Address Management |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Passed |

## Objective

Verify that users can successfully add and save a new delivery address in the Navch application.

## Preconditions

- The user is logged in to the Navch application.
- The address management section is accessible.

## Test Steps

| Step | Action |
|---|---|
| 1 | Open the address management section. |
| 2 | Select the option to add a new address. |
| 3 | Enter the required delivery address information. |
| 4 | Select the Save button. |
| 5 | Navigate away from the address management section. |
| 6 | Return to the address management section. |
| 7 | Check whether the newly added address is displayed. |

## Test Data

- Application: Navch Android App
- Address: New delivery address with the required information

## Expected Result

The application should successfully save the new delivery address.

## Actual Result

The address was saved but did not appear immediately after saving. It appeared after navigating away and reopening the address section.

## Related Bug

NAVCH-004 (Immediate address display issue is covered separately in TC-011.)

## Status

PASS