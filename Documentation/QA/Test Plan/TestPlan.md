# Navch Android Application – Test Plan

**Experience:** Real-World Volunteer QA – Navch Android App  
**Role:** QA Tester (Volunteer)  
**Application:** Navch Android Application  
**Testing Type:** Manual Application Testing  
**Testing Approach:** Exploratory Testing and Functional Testing  
**Prepared By:** Ganzorig Arvinbileg  
**Platform:** Android  
**Environment:** Android Studio Emulator  
**Operating System:** Windows 11  

---

## 1. Introduction

This document describes the test plan for the Navch Android application. The purpose of this volunteer QA engagement was to evaluate the application's functionality and usability through manual testing.

Exploratory testing was performed to identify potential defects and issues in different parts of the application. The findings from this testing were used to create structured test scenarios, detailed test cases, and bug reports.

## 2. Testing Objectives

The main objectives of this testing engagement were:

- Verify that the application's main features work as expected.
- Identify functional and user interface defects.
- Evaluate the application's behavior in different screen orientations.
- Test input validation and error handling.
- Verify data persistence after refreshing or restarting the application.
- Evaluate navigation between different pages.
- Identify usability issues that may affect the user experience.
- Document defects with clear reproduction steps and expected results.

## 3. Scope of Testing

### 3.1 In Scope

The following application features were included in testing:

| Feature | Testing Focus |
|---|---|
| Authentication | Login, registration, and account validation |
| Product Selection | Product details and product options |
| Shopping Cart | Adding items and cart persistence |
| Checkout | Checkout navigation and functionality |
| Address Management | Adding and saving addresses |
| Payment | Payment method selection and interaction |
| User Profile | Editing and saving profile information |
| User Interface | Layout, screen orientation, and keyboard behavior |
| Navigation | Back navigation and page transitions |
| Input Validation | Handling valid and invalid user inputs |

### 3.2 Out of Scope

The following areas were excluded from this testing engagement:

- Performance and load testing.
- Security penetration testing.
- Backend API testing.
- Database-level testing.
- Payment gateway security and real financial transactions.
- Compatibility testing across multiple physical Android devices.
- Automated testing.

## 4. Testing Approach

Manual testing techniques were used to evaluate the application's behavior.

### 4.1 Exploratory Testing

Exploratory testing was performed without following predefined test cases. The application features were explored by interacting with different elements and identifying unexpected behavior.

### 4.2 Functional Testing

Functional testing was used to verify whether application features worked according to their expected behavior.

### 4.3 Negative Testing

Negative testing was used to check how the application handled invalid inputs, unexpected actions, and incorrect user behavior.

### 4.4 UI Testing

UI testing was used to evaluate the application's layout, visibility, responsiveness, and usability.

## 5. Test Environment

| Component | Configuration |
|---|---|
| Application | Navch Android Application |
| Device | Android Emulator |
| Testing Tool | Android Studio |
| Operating System | Windows 11 |
| Network | Wi-Fi |
| Testing Type | Manual Testing |
| Testing Approach | Exploratory and Functional Testing |

## 6. QA Deliverables

The following QA documents were prepared during this volunteer testing engagement:

1. Test Plan
2. Test Scenarios
3. Detailed Test Cases
4. Bug Reports
5. Test Execution Report

## 7. Entry Criteria

Testing could begin when:

- The application was available and could be launched.
- The Android emulator was configured.
- Access to the application's main features was available.
- A suitable network connection was available.

## 8. Exit Criteria

Testing was considered complete when:

- Planned test scenarios had been documented.
- Detailed test cases had been created and evaluated.
- Identified defects had been documented.
- Test execution results had been recorded.
- The test execution report had been completed.

## 9. Risks and Limitations

Potential risks and limitations included:

- Application crashes could interrupt testing.
- Network issues could affect application behavior.
- Some features might depend on backend services.
- Testing was limited to an Android emulator.
- Application behavior might differ on physical devices.
- Some defects might be difficult to reproduce consistently.

## 10. Conclusion

This test plan establishes the scope, objectives, approach, and environment used to evaluate the Navch Android application.

During this volunteer QA engagement, manual testing activities included exploratory testing, functional testing, test case development, defect documentation, and test execution reporting.

The testing documentation and results are organized in this repository to demonstrate the QA work performed on a real-world Android application.