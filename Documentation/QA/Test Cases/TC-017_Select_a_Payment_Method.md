# TC-017 – Select a Payment Method

| Field | Details |
|---|---|
| Test Case ID | TC-017 |
| Test Case Title | Select a Payment Method |
| Module | Checkout and Payment |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that users can select an available payment method during the checkout process.

## Preconditions

- The user is logged in to the Navch application.
- The checkout process has reached the payment section.

## Test Steps

| Step | Action |
|---|---|
| 1 | Navigate to the payment section during checkout. |
| 2 | Review the available payment methods. |
| 3 | Select an available payment option. |
| 4 | Observe whether the selected payment method responds to the selection. |

## Test Data

- Application: Navch Android App
- Section: Payment
- Input: Available payment method

## Expected Result

The application should allow the user to select an available payment method.

## Actual Result

The payment options were unresponsive and could not be selected.

## Related Bug

NAVCH-008

## Status

FAIL