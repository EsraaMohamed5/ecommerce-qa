
# Test Plan – E-commerce QA Project

- Application: Automation Exercise
- Author: Esraa Mohamed
- Version: 0.1
- Status: Initial Draft
- Approach: Risk-Based Testing

## 1. Objective

Validate the functionality, reliability, and data
integrity of core e-commerce user journeys.
Identify defects and prioritize testing based on
product risks and business criticality.

## 2. In Scope

- User registration and account creation.
- Login, logout, and session management.
- Product search, filtering, and product details.
- Cart operations, persistence, and calculations.
- Checkout and shipping address consistency.
- Simulated payment and order confirmation.
- Contact form and newsletter subscription.
- Functional testing of documented public APIs.

## 3. Out of Scope

- Real payments and payment gateway integrations.
- Admin and back-office functionality.
- Native mobile applications.
- Load and stress testing against the live website.
- Penetration testing and intrusive security testing.
- Direct database validation.

## 4. Testing Approach

- Risk-based, exploratory, and black-box testing.
- Positive and negative functional testing.
- Equivalence partitioning and boundary value analysis.
- Decision table and state transition testing.
- API, regression, and selected automated UI testing.
- Defect reporting with supporting evidence.

Test execution will follow the priorities defined
in the [Risk Map](risk-map.md).

## 5. Test Environment

- URL: https://automationexercise.com/
- Environment: Public practice website.
- Platform: Windows.
- Primary browser: Google Chrome.
- Secondary browsers: Edge and Firefox (planned).
- Tools: Chrome DevTools, Postman, Playwright
  (planned), Git, and GitHub.
- Test data: Dedicated test accounts, sample
  addresses, and dummy payment information.

## 6. Entry and Exit Criteria

### Entry Criteria

- Application is accessible.
- Test scope and risk priorities are defined.
- Test environment, tools, and data are ready.
- Relevant test cases are prepared.

### Exit Criteria

- 100% of P1 test cases executed.
- At least 90% of planned test cases executed.
- All 10 primary risks mapped to test cases.
- No unresolved Critical or High severity defects
  affecting core business flows.
- Defects, blocked tests, and residual risks documented.
- Test summary report completed.

Unmet exit criteria will be documented in the
final report. Testing may conclude with known
defects because the application is externally managed.

## 7. Deliverables

- Test plan and risk map.
- Exploratory testing documentation.
- Manual test cases and risk traceability matrix.
- Test execution results and bug reports.
- API test collection and results.
- Automated UI test scripts.
- Performance testing results, subject to an
  authorized test environment being available.
- Final test summary report.
