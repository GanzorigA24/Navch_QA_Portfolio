# TC-012 – Validate Special Characters in the Phone Number Field

| Field | Details |
|---|---|
| Test Case ID | TC-012 |
| Test Case Title | Validate Special Characters in the Phone Number Field |
| Module | Address Management |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that the application properly validates special characters entered in the phone number field and handles invalid input without crashing.

## Preconditions

- The user is logged in to the Navch application.
- The Add Address form is accessible.

## Test Steps

| Step | Action |
|---|---|
| 1 | Open the checkout section. |
| 2 | Select the option to add a new delivery address. |
| 3 | Enter special characters in the phone number field. |
| 4 | Submit the address form. |
| 5 | Observe how the application handles the invalid phone number input. |

## Test Data

- Application: Navch Android App
- Phone Number: Special characters entered in the phone number field

## Expected Result

The application should validate the phone number and display an appropriate error message without crashing.

## Actual Result

The application crashed after special characters were entered in the phone number field and the form was submitted.

## Related Bug

NAVCH-005

## Status

FAIL