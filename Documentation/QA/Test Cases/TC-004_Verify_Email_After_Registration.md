# TC-004 – Verify Email After Registration

| Field | Details |
|---|---|
| Test Case ID | TC-004 |
| Test Case Title | Verify Email After Registration |
| Module | Authentication |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that the Navch application sends an email verification message after a user completes the registration process.

## Preconditions

- The user has completed the registration process.
- The user has access to the email account used during registration.

## Test Steps

| Step | Action |
|---|---|
| 1 | Register a new account in the Navch application. |
| 2 | Submit the registration form. |
| 3 | Open the email inbox associated with the registered account. |
| 4 | Check for an email verification message from Navch. |
| 5 | Check the spam or junk folder if no verification email is found. |

## Test Data

- Account Type: Newly registered account
- Email: Email address used during registration

## Expected Result

The application should send an email verification message when email verification is required.

## Actual Result

No email verification message was received in the registered email account.

## Related Bug

NAVCH-002

## Status

FAIL