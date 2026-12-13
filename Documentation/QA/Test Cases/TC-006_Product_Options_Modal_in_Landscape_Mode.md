# TC-006 – Check Product Options Modal in Landscape Mode

| Field | Details |
|---|---|
| Test Case ID | TC-006 |
| Test Case Title | Check Product Options Modal in Landscape Mode |
| Module | Product and Shopping Cart |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that the product options modal remains fully accessible when the device is rotated to landscape mode, including access to the Add to Cart button.

## Preconditions

- The Navch app is open.
- A product with selectable options is available.

## Test Steps

| Step | Action |
|---|---|
| 1 | Select a product from the product listing. |
| 2 | Open the product options modal. |
| 3 | Rotate the Android emulator to landscape mode. |
| 4 | Inspect the modal layout and displayed options. |
| 5 | Check whether the Add to Cart button is visible and accessible. |

## Test Data

- Application: Navch Android App
- Product: A product with selectable options
- Device Orientation: Landscape

## Expected Result

- The product options modal should adjust correctly to landscape orientation.
- All product options should remain accessible.
- The Add to Cart button should remain visible or accessible through scrolling.

## Actual Result

The modal did not support scrolling in landscape mode. As a result, the Add to Cart button became hidden and inaccessible.

## Related Bug

NAVCH-001

## Status

FAIL