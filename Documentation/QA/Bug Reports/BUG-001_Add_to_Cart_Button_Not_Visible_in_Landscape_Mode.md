# BUG-001 – Add-to-Cart Button Not Visible in Landscape Mode

| Field | Details |
|---|---|
| Bug ID | BUG-001 |
| Title | Add-to-Cart Button Not Visible in Landscape Mode |
| Severity | High |
| Priority | High |
| Module | Product Selection |
| Application | Navch Android App |
| Testing Type | Manual Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Status | Open |

## Description

When the device is rotated to landscape mode while the product options modal is open, the Add to Cart button becomes hidden and cannot be accessed.

## Preconditions

- The Navch app is running.
- A product with selectable options is available.

## Steps to Reproduce

| Step | Action |
|---|---|
| 1 | Open the Navch app. |
| 2 | Select a product. |
| 3 | Open the product options modal. |
| 4 | Rotate the device to landscape mode. |
| 5 | Try to locate and use the Add to Cart button. |

## Expected Result

The modal should adjust to landscape mode. All options and the Add to Cart button should remain visible or be accessible through scrolling.

## Actual Result

The modal does not support scrolling in landscape mode, and the Add to Cart button becomes hidden.

## Impact

Users may be unable to add products to their shopping cart when using landscape mode.

## Related Test Case

TC-006 – Check Product Options Modal in Landscape Mode