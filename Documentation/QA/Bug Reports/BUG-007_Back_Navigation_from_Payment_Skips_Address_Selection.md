# BUG-007 – Back Navigation from Payment Skips Address Selection

| Field | Details |
|---|---|
| Bug ID | BUG-007 |
| Title | Back Navigation from Payment Skips Address Selection |
| Severity | Medium |
| Priority | Medium |
| Module | Checkout Navigation |
| Application | Navch Android App |
| Testing Type | Manual Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Status | Open |

## Description

When the user navigates backward from the payment section, the application skips the address selection step and returns directly to the shopping cart.

## Preconditions

- The user is logged in.
- The checkout process has reached the payment section.
- An address has been selected.

## Steps to Reproduce

| Step | Action |
|---|---|
| 1 | Open the shopping cart. |
| 2 | Continue to checkout. |
| 3 | Select a delivery address. |
| 4 | Navigate to the payment section. |
| 5 | Select the back navigation option. |

## Expected Result

The application should return to the previous checkout step, such as address selection.

## Actual Result

The application skips the address selection step and returns directly to the shopping cart.

## Impact

Users may need to repeat checkout steps and may experience confusion during the purchase process.

## Related Test Cases

- TC-016 – Verify Back Navigation from Payment Section