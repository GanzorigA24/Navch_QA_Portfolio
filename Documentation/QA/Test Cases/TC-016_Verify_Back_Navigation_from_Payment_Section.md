# TC-016 – Verify Back Navigation from the Payment Section

| Field | Details |
|---|---|
| Test Case ID | TC-016 |
| Test Case Title | Verify Back Navigation from the Payment Section |
| Module | Checkout and Payment |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that selecting the back navigation option from the payment section returns the user to the previous checkout step instead of skipping the address selection step.

## Preconditions

- The user is logged in to the Navch application.
- The user has entered the checkout process.
- The payment section is open.
- A delivery address has been selected.

## Test Steps

| Step | Action |
|---|---|
| 1 | Navigate through the checkout process to the payment section. |
| 2 | Select the back navigation option. |
| 3 | Observe which screen is displayed. |
| 4 | Verify whether the user is returned to the address selection step. |

## Test Data

- Application: Navch Android App
- Checkout State: Payment section
- Delivery Address: Previously selected address

## Expected Result

The application should return the user to the previous checkout step, such as the address selection section.

## Actual Result

Back navigation from the payment section skipped the address selection step and returned the user directly to the shopping cart.

## Related Bug

NAVCH-007

## Status

FAIL