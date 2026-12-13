# TC-009 – Verify Cart Items After Restarting the App

| Field | Details |
|---|---|
| Test Case ID | TC-009 |
| Test Case Title | Verify Cart Items After Restarting the App |
| Module | Product and Shopping Cart |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that products added to the shopping cart remain saved and available after completely closing and reopening the Navch application.

## Preconditions

- The Navch app is open.
- At least one product has been added to the shopping cart.

## Test Steps

| Step | Action |
|---|---|
| 1 | Add one or more products to the shopping cart. |
| 2 | Close the Navch application completely. |
| 3 | Reopen the Navch application. |
| 4 | Open the shopping cart. |
| 5 | Check whether the previously added products are still displayed. |

## Test Data

- Application: Navch Android App
- Products: Products added to the shopping cart

## Expected Result

The shopping cart should retain all previously added products after the application is completely closed and restarted.

## Actual Result

The previously added cart items were lost after restarting the application.

## Related Bug

NAVCH-003

## Status

FAIL