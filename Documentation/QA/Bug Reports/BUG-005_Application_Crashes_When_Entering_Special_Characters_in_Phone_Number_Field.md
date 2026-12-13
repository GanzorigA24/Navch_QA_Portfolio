# BUG-005 – Application Crashes When Entering Special Characters in Phone Number Field

| Field | Details |
|---|---|
| Bug ID | BUG-005 |
| Title | Application Crashes When Entering Special Characters in Phone Number Field |
| Severity | High |
| Priority | High |
| Module | Address Management / Input Validation |
| Application | Navch Android App |
| Testing Type | Manual Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Status | Open |

## Description

The application crashes when special characters are entered into the phone number field while adding a delivery address.

## Preconditions

- The user is logged in.
- The checkout section is accessible.

## Steps to Reproduce

| Step | Action |
|---|---|
| 1 | Open the checkout section. |
| 2 | Select the option to add a new address. |
| 3 | Enter special characters in the phone number field. |
| 4 | Attempt to save the address. |

## Expected Result

The application should validate the phone number and display an appropriate error message without crashing.

## Actual Result

The application crashes after special characters are entered and the form is submitted.

## Impact

Users may lose their entered information and cannot continue adding an address.

## Related Test Case

TC-012 – Validate Special Characters in the Phone Number Field