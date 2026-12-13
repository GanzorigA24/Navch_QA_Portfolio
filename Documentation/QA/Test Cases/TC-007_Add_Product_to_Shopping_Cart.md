# TC-007 – Add a Product to the Shopping Cart

| Field | Details |
|---|---|
| Test Case ID | TC-007 |
| Test Case Title | Add a Product to the Shopping Cart |
| Module | Product and Shopping Cart |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Passed |

## Objective

Verify that users can successfully add a selected product to the shopping cart and see it displayed in the cart.

## Preconditions

- The Navch app is open.
- At least one product is available in the product listing.

## Test Steps

| Step | Action |
|---|---|
| 1 | Open the product listing. |
| 2 | Select an available product. |
| 3 | Choose the required product options, if applicable. |
| 4 | Select the Add to Cart button. |
| 5 | Open the shopping cart. |
| 6 | Verify that the selected product is displayed in the cart. |

## Test Data

- Application: Navch Android App
- Product: An available product from the product listing

## Expected Result

The selected product should be successfully added to the shopping cart and displayed in the cart.

## Actual Result

Products could be added to the shopping cart during testing. Cart persistence issues after refreshing or restarting the application were documented separately.

## Related Bug

NAVCH-003 (Cart persistence issue; covered separately in TC-008 and TC-009.)

## Status

PASS