# BUG-008 – Payment Options Are Unresponsive

| Field | Details |
|---|---|
| Bug ID | BUG-008 |
| Title | Payment Options Are Unresponsive |
| Severity | High |
| Priority | High |
| Module | Payment |
| Application | Navch Android App |
| Testing Type | Manual Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Status | Open |

## Description

The available payment options do not respond when the user attempts to select them.

## Preconditions

- The user is logged in.
- The checkout process has reached the payment section.

## Steps to Reproduce

| Step | Action |
|---|---|
| 1 | Open the shopping cart. |
| 2 | Continue to checkout. |
| 3 | Navigate to the payment section. |
| 4 | Review the available payment options. |
| 5 | Attempt to select a payment method. |

## Expected Result

The user should be able to select an available payment method and continue the checkout process.

## Actual Result

The payment options are unresponsive and cannot be selected.

## Impact

Users may be unable to complete the checkout process.

## Related Test Cases

- TC-017 – Select a Payment Method