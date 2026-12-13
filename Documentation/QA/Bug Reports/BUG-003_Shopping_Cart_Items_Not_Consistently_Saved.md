# BUG-003 – Shopping Cart Items Not Consistently Saved

| Field | Details |
|---|---|
| Bug ID | BUG-003 |
| Title | Shopping Cart Items Not Consistently Saved |
| Severity | High |
| Priority | High |
| Module | Shopping Cart |
| Application | Navch Android App |
| Testing Type | Manual Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Status | Open |

## Description

Shopping cart items are not consistently retained after refreshing or restarting the application.

## Preconditions

- The user can access the shopping cart.
- Products are available to add to the cart.

## Steps to Reproduce

| Step | Action |
|---|---|
| 1 | Add one or more products to the shopping cart. |
| 2 | Refresh the application. |
| 3 | Check the shopping cart. |
| 4 | Add additional products. |
| 5 | Refresh the application again. |
| 6 | Close the app completely and reopen it. |
| 7 | Check the shopping cart again. |

## Expected Result

All previously added products should remain in the shopping cart after refreshing or restarting the application.

## Actual Result

- Some products remained after refreshing.
- Newly added products disappeared after another refresh.
- Cart items were lost after restarting the application.

## Impact

Users may lose selected products and need to add them again.

## Related Test Cases

- TC-008 – Verify Cart Items After Refreshing the App
- TC-009 – Verify Cart Items After Restarting the App