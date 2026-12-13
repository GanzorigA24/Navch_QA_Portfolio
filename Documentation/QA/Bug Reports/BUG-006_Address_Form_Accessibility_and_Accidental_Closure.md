# BUG-006 – Address Form Cannot Be Fully Accessed and Can Close Accidentally

| Field | Details |
|---|---|
| Bug ID | BUG-006 |
| Title | Address Form Cannot Be Fully Accessed and Can Close Accidentally |
| Severity | Medium–High |
| Priority | Medium |
| Module | Address Management / User Interface |
| Application | Navch Android App |
| Testing Type | Manual Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Status | Open |

## Description

The address form has accessibility problems in landscape mode and can close unexpectedly when the user taps outside the form.

## Preconditions

- The user is logged in.
- The Add Address form is open.

## Steps to Reproduce

| Step | Action |
|---|---|
| 1 | Open the Add Address form. |
| 2 | Rotate the device to landscape mode. |
| 3 | Try to access all form fields. |
| 4 | Enter some address information. |
| 5 | Tap outside the form. |

## Expected Result

The form should allow users to access all fields through scrolling or proper layout adjustment. It should not close unexpectedly without warning or confirmation.

## Actual Result

- The form does not support scrolling properly in landscape mode.
- The form closes when the user taps outside it.
- Entered information may be lost.

## Impact

Users may be unable to complete the address form or may lose information they already entered.

## Related Test Cases

- TC-013 – Check Address Form Accessibility in Landscape Mode
- TC-014 – Check Whether the Address Form Closes When Tapping Outside