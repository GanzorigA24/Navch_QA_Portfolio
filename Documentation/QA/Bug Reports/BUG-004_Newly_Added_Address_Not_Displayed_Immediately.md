# BUG-004 – Newly Added Address Not Displayed Immediately

| Field | Details |
|---|---|
| Bug ID | BUG-004 |
| Title | Newly Added Address Not Displayed Immediately |
| Severity | Medium |
| Priority | Medium |
| Module | Address Management |
| Application | Navch Android App |
| Testing Type | Manual Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Status | Open |

## Description

After saving a new delivery address, the address does not appear immediately in the address list.

## Preconditions

- The user is logged in.
- The address management section is accessible.

## Steps to Reproduce

| Step | Action |
|---|---|
| 1 | Open the address management section. |
| 2 | Select the option to add a new address. |
| 3 | Enter the required address information. |
| 4 | Save the address. |
| 5 | Check the address list immediately. |

## Expected Result

The newly saved address should appear in the address list immediately after saving.

## Actual Result

The new address does not appear immediately. It becomes visible only after navigating away and reopening the address section.

## Impact

Users may think their address was not saved successfully.

## Related Test Case

TC-011 – Verify Newly Saved Address Appears Immediately