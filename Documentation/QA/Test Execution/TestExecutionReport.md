# Test Execution Report – Navch Android App

## Test Information

| Field | Details |
|---|---|
| Testing Engagement | Real-World Volunteer QA – Navch Android App |
| Role | QA Tester (Volunteer) |
| Application | Navch Android App |
| Test Environment | Android Studio Emulator |
| Computer OS | Windows 11 |
| Testing Type | Manual Functional Testing and Exploratory Testing |
| Total Test Cases | 20 |
| Passed | 5 |
| Failed | 15 |
| Not Executed | 0 |
| Pass Rate | 25% |
| Overall Result | FAILED |

## Objective

The objective of testing was to evaluate the main features and functionality of the Navch Android application.

Testing focused on identifying functional defects, usability problems, navigation errors, input validation issues, and unexpected application behavior.

## Testing Scope

The testing covered the following areas:

- User authentication and registration
- Product details and product options
- Shopping cart functionality
- Shopping cart data persistence
- Address management
- Input validation
- Checkout navigation
- Payment method selection
- User profile management
- Application behavior in landscape mode
- Keyboard handling and input field visibility

## Execution Summary

A total of 20 test cases were executed during manual and exploratory testing.

Five test cases passed, while 15 test cases failed due to functional and usability issues identified during testing.

The overall pass rate was 25%.

### Test Execution by Module

| Module | Total | Passed | Failed | Pass Rate |
|---|---:|---:|---:|---:|
| Authentication | 4 | 1 | 3 | 25% |
| Product and Shopping Cart | 5 | 2 | 3 | 40% |
| Address Management | 5 | 1 | 4 | 20% |
| Checkout and Payment | 3 | 1 | 2 | 33.3% |
| User Profile | 3 | 0 | 3 | 0% |
| **Total** | **20** | **5** | **15** | **25%** |

## Defect Summary

During testing, 10 defects were identified and documented.

The identified defects affected several important application areas, including authentication, shopping cart persistence, address management, checkout, payment selection, and user profile management.

All identified defects were documented separately using the following bug IDs:

| Bug ID | Issue Summary | Severity | Priority |
|---|---|---|---|
| BUG-001 | Add-to-cart button hidden in landscape mode | High | High |
| BUG-002 | Inconsistent authentication behavior and missing email verification | High | High |
| BUG-003 | Shopping cart items not consistently saved | High | High |
| BUG-004 | Newly added address not displayed immediately | Medium | Medium |
| BUG-005 | Application crashes when entering special characters in phone number field | High | High |
| BUG-006 | Address form cannot be fully accessed and can close accidentally | Medium–High | Medium |
| BUG-007 | Back navigation from payment skips address selection | Medium | Medium |
| BUG-008 | Payment options are unresponsive | High | High |
| BUG-009 | Profile input field hidden by keyboard | Medium | Medium |
| BUG-010 | Profile updates not retained after app restart | High | High |

## Final Result

**Initial Testing Status: FAILED**

A total of 20 test cases were executed. Five passed and 15 failed.

The testing identified 10 defects that require further investigation and correction before the application can provide a more reliable user experience.

## Conclusion

Manual functional and exploratory testing of the Navch Android application was completed as part of this volunteer QA engagement.

The testing identified several issues affecting important application features, particularly authentication, shopping cart persistence, address management, checkout, payment selection, and profile data persistence.

The module-level results show that User Profile and Address Management had the lowest pass rates during initial testing.

This report provides a documented overview of the application's behavior during initial testing and a reference for future bug fixes and retesting.

---

**Experience Type:** Real-World Volunteer QA Experience  
**Application:** Navch Android App  
**Role:** QA Tester (Volunteer)