# TC-008 – Verify Cart Items After Refreshing the App

| Field | Details |
|---|---|
| Test Case ID | TC-008 |
| Test Case Title | Verify Cart Items After Refreshing the App |
| Module | Product and Shopping Cart |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that products added to the shopping cart remain available after refreshing the Navch application.

## Preconditions

- The Navch app is open.
- At least one product has been added to the shopping cart.

## Test Steps

| Step | Action |
|---|---|
| 1 | Add a product to the shopping cart. |
| 2 | Refresh the Navch application. |
| 3 | Open the shopping cart. |
| 4 | Check whether the previously added product is still displayed. |
| 5 | Add another product to the shopping cart. |
| 6 | Refresh the application again. |
| 7 | Check whether both products remain in the shopping cart. |

## Test Data

- Application: Navch Android App
- Products: Products added to the shopping cart

## Expected Result

All previously added products should remain in the shopping cart after refreshing the application.

## Actual Result

Some previously added products remained after refreshing, but newly added products disappeared.

## Related Bug

NAVCH-003

## Status

FAIL