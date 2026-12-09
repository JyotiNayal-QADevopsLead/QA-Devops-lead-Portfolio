# Test Case Design and Defect Management

## 1. Project Overview
This project demonstrates test case design techniques, test execution, defect reporting and test result analysis using a sample mobile login application.

## 2. Testing Scope
- Login functionality
- Username validation
- Password validation
- Empty field validation
- Invalid credential handling
- Successful login
- Session validation

## 3. Test Design Techniques
- Equivalence Partitioning
- Boundary Value Analysis
- Positive Testing
- Negative Testing
- Decision Table Testing
- Exploratory Testing

## 4. Sample Test Cases

| Test ID | Scenario | Expected Result |
|---|---|---|
| TC001 | Valid username and password | Login successful |
| TC002 | Invalid username | Error message displayed |
| TC003 | Invalid password | Login rejected |
| TC004 | Empty username | Validation message displayed |
| TC005 | Empty password | Validation message displayed |
| TC006 | Both fields empty | Required field messages displayed |
| TC007 | Password masking | Password characters masked |
| TC008 | Leading/trailing spaces | Input handled as per requirements |
| TC009 | Multiple failed login attempts | Security policy enforced |
| TC010 | Logout after login | User session terminated |

## 5. Defect Reporting Template

| Field | Description |
|---|---|
| Defect ID | BUG-001 |
| Title | Login validation issue |
| Severity | High |
| Priority | High |
| Environment | Sample test environment |
| Steps to Reproduce | Document exact steps |
| Expected Result | Correct validation |
| Actual Result | Observed behaviour |
| Status | Open |

## 6. Defect Lifecycle
1. New
2. Assigned
3. Open
4. Fixed
5. Retest
6. Verified
7. Closed

Other possible outcomes include Reopened, Rejected and Deferred.

## 7. Test Execution Summary Template

| Metric | Value |
|---|---:|
| Total test cases | 100 |
| Passed | 85 |
| Failed | 10 |
| Blocked | 5 |
| Not executed | 0 |

Note: These are illustrative sample figures, not actual project results.

## 8. QA Lead Responsibilities
- Review test coverage.
- Prioritise test execution.
- Monitor defect status.
- Coordinate with development.
- Review test reports.
- Communicate quality risks.

## 9. Expected Outcome
A structured test management approach with improved defect visibility and measurable test execution reporting.

---
**Portfolio Note:** This is a sample testing exercise created for demonstration and does not contain confidential company information.
