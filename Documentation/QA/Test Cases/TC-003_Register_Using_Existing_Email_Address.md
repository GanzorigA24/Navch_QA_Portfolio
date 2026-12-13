# TC-003 – Register Using an Existing Email Address

| Field | Details |
|---|---|
| Test Case ID | TC-003 |
| Test Case Title | Register Using an Existing Email Address |
| Module | Authentication |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that the application detects an email address already associated with an existing account and prevents duplicate account registration.

## Preconditions

- A Navch account already exists with the email address being tested.
- The user is on the registration screen.

## Test Steps

| Step | Action |
|---|---|
| 1 | Open the Navch registration screen. |
| 2 | Enter an email address already associated with an existing account. |
| 3 | Complete the required registration fields. |
| 4 | Submit the registration form. |
| 5 | Observe the application's response to the existing email address. |

## Test Data

- Account Status: Existing account
- Email Address: Email address already registered in Navch

## Expected Result

- The application should recognize that the email address is already associated with an account.
- The application should display a clear message explaining that the account already exists.
- The application should not create a duplicate account.

## Actual Result

The application did not provide a clear warning indicating that the email address was already associated with an existing account.

## Related Bug

NAVCH-002

## Status

FAIL