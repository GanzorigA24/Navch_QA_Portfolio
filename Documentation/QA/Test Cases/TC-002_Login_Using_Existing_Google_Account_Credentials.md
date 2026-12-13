# TC-002 – Login Using an Existing Google Account's Email and Password

| Field | Details |
|---|---|
| Test Case ID | TC-002 |
| Test Case Title | Login Using an Existing Google Account's Email and Password |
| Module | Authentication |
| Test Type | Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Test Status | Failed |

## Objective

Verify that a user who has already registered through Google Sign-In can log in using the email address associated with that account and the corresponding password.

## Preconditions

- The user has an existing Navch account created through Google Sign-In.
- The user is on the Navch login screen.
- The email address associated with the Google account is available.

## Test Steps

| Step | Action |
|---|---|
| 1 | Open the Navch login screen. |
| 2 | Enter the email address associated with the existing Google account. |
| 3 | Enter the account password. |
| 4 | Select the login button. |
| 5 | Observe the application's authentication response. |

## Test Data

- Account Type: Existing Google account
- Email Address: Email associated with the existing Google account
- Password: Corresponding account password

## Expected Result

- The application should recognize the existing account.
- If email and password login is supported, the user should be able to log in with valid credentials.
- If this login method is not supported for Google-registered accounts, the application should clearly explain the supported authentication method.

## Actual Result

The application displayed an "Invalid credentials" message even though the entered email address belonged to an existing Google account.

## Related Bug

NAVCH-002

## Status

FAIL