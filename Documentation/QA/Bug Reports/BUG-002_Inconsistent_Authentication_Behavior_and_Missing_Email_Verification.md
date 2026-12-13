# BUG-002 – Inconsistent Authentication Behavior and Missing Email Verification

| Field | Details |
|---|---|
| Bug ID | BUG-002 |
| Title | Inconsistent Authentication Behavior and Missing Email Verification |
| Severity | High |
| Priority | High |
| Module | Authentication |
| Application | Navch Android App |
| Testing Type | Manual Functional Testing |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Status | Open |

## Description

Authentication behavior is inconsistent when using Google sign-in and email/password login. The application also does not provide a clear duplicate-account warning or send an email verification message during the tested registration flow.

## Preconditions

- The user has an account created through Google sign-in.
- The user can access the login and registration screens.

## Steps to Reproduce

| Step | Action |
|---|---|
| 1 | Sign in using a Google account. |
| 2 | Return to the login screen. |
| 3 | Attempt to log in using the same email address and password. |
| 4 | Attempt to register again using the same email address. |
| 5 | Check the registered email inbox for a verification message. |

## Expected Result

The application should handle existing accounts consistently, display an appropriate message when an email is already registered, and send an email verification message when required.

## Actual Result

- Email/password login displayed an "Invalid credentials" message.
- The registration flow did not provide a clear duplicate-account warning.
- No email verification message was received.

## Impact

Users may become confused about their account status or experience difficulties accessing their accounts.

## Related Test Cases

- TC-002 – Login Using an Existing Google Account's Email and Password
- TC-003 – Register Using an Existing Email Address
- TC-004 – Verify Email After Registration