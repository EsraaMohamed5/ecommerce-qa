
# Risk Map – E-commerce QA Project

## 1. Document Information

| Field | Details |
|---|---|
| Application | Automation Exercise |
| Author | Esraa Mohamed |
| Version | 1.0 |
| Phase | Week 1 – Exploratory Testing |
| Status | Initial Baseline |
| Approach | Risk-Based Testing |

## 2. Objective

Identify, assess, and prioritize product risks to guide
test design, test execution, and test coverage.

The assessment is based on exploratory testing,
observed application behavior, potential failure modes,
and estimated business impact.

## 3. Risk Assessment Methodology

Each risk is evaluated using two factors:

- Probability (P): Estimated likelihood of failure,
  based on available evidence.
- Impact (I): Potential consequences of the failure
  for users and business operations.

**Risk Score = Probability × Impact**

### 3.1 Probability Criteria

| Score | Criteria |
|---|---|
| 1 | Very unlikely — strong evidence of effective controls. |
| 2 | A relevant control is observed, but its effectiveness is not fully verified. |
| 3 | Not tested — insufficient evidence to assess likelihood. |
| 4 | Likely — strong indications or partial evidence of failure. |
| 5 | Observed — failure mode confirmed. |

A probability score of 3 is the default when
insufficient evidence is available. It does not
represent a statistically measured likelihood.

### 3.2 Impact Criteria

| Score | Criteria |
|---|---|
| 1 | Cosmetic issue with no functional impact. |
| 2 | Minor inconvenience with limited functional impact. |
| 3 | Additional operational or customer support workload. |
| 4 | User cannot complete an essential business flow. |
| 5 | Financial loss or significant exposure of user data. |

### 3.3 Risk Classification

| Risk Score | Risk Level |
|---|---|
| 1–5 | Low |
| 6–11 | Medium |
| 12–19 | High |
| 20–25 | Critical |

## 4. Business Criticality and Test Priority

Business criticality represents the importance
of a function to business operations.

It is assessed independently of the calculated
risk level.

### 4.1 Business Criticality Criteria

| Level | Definition |
|---|---|
| Critical | Essential to financial integrity, security, customer data, or core transactions. |
| High | Important to core user journeys and business operations. |
| Moderate | Supports users or operational activities without directly blocking core transactions. |
| Low | Secondary functionality with limited business impact. |

### 4.2 Test Priority Criteria

| Priority | Definition |
|---|---|
| P1 – Highest | Core business flows, security, financial integrity, and critical dependencies. |
| P2 – Normal | Important functionality affecting user experience or business operations. |
| P3 – Lowest | Secondary functionality with limited business impact. |

### 4.3 Test Prioritization Rules

Test priority is determined based on:

- Risk score.
- Business criticality.
- Potential financial impact.
- Security and customer data protection.
- Impact on core user journeys.
- Dependencies between application modules.

Risks with identical scores may have different
testing priorities.

Real payment processing is business-critical
but outside the testing scope.

Payment testing is limited to simulated payment
flows using dummy data.

## 5. Risk Register

| ID | Module | Risk Description | P | I | Score | Risk Level | Business Criticality | Priority |
|---|---|---|---|---|---|---|---|---|
| R-001 | Checkout & Payment | Invalid payment processing | 3 | 5 | 15 | High | Critical | P1 |
| R-002 | Registration & Checkout | Invalid shipping address accepted and used during checkout | 3 | 5 | 15 | High | Critical | P1 |
| R-003 | Pricing & Promotions | Advertised discount not applied to eligible products | 4 | 3 | 12 | High | High | P2 |
| R-004 | Contact Us | Contact form accepts submissions without message content | 5 | 3 | 15 | High | Moderate | P2 |
| R-005 | Newsletter | Invalid email formats accepted during subscription | 5 | 2 | 10 | Medium | Low | P3 |
| R-006 | Authentication & Authorization | Unauthorized access to protected resources or another user's data | 3 | 5 | 15 | High | Critical | P1 |
| R-007 | Registration | Account creation without email ownership verification | 5 | 3 | 15 | High | High | P2 |
| R-008 | Cart | Unexpected loss of cart items across sessions | 3 | 4 | 12 | High | High | P1 |
| R-009 | Cart & Checkout | Incorrect or inconsistent order totals | 3 | 5 | 15 | High | Critical | P1 |
| R-010 | Product Search & Filtering | Incorrect or incomplete search and filtering results | 3 | 4 | 12 | High | High | P2 |

## 6. Evidence and Assessment Rationale

| Risk ID | Evidence | Status |
|---|---|---|
| R-001 | Invalid dummy payment information was accepted during simulated order confirmation. Real payment validation cannot be assessed. | Not testable here — payments simulated |
| R-002 | Registration address details are used during checkout. Acceptance of specific invalid address values requires further verification. | Suspected |
| R-003 | A 50% Flash Sale banner was displayed, but no discount was observed. Promotion eligibility remains unverified. | Partial evidence |
| R-004 | Contact form submission succeeded with a valid email and an empty message. | Observed |
| R-005 | Invalid email formats were accepted during newsletter subscription. | Observed |
| R-006 | Checkout required authentication after logout. Cross-account authorization remains untested. | Partially tested |
| R-007 | Account creation succeeded without email ownership verification. | Observed |
| R-008 | Guest cart items persisted after login. Persistence across browser sessions remains untested. | Partially tested |
| R-009 | Basic price × quantity calculations were correct. End-to-end total consistency remains untested. | Partially tested |
| R-010 | Basic product search worked successfully. Comprehensive search and filtering remain untested. | Partially tested |

Observed behavior does not automatically indicate
a confirmed defect. Expected behavior must be
established before defect classification.

## 7. Risk-Based Test Coverage

| Coverage ID | Risk ID | Proposed Test Coverage | Priority |
|---|---|---|---|
| COV-001 | R-001 | Verify simulated payment field validation and order confirmation behavior using dummy data. | P1 |
| COV-002 | R-002 | Verify invalid address handling and address consistency between registration and checkout. | P1 |
| COV-003 | R-003 | Verify promotion eligibility and discounted price consistency across product, cart, and checkout pages. | P2 |
| COV-004 | R-004 | Submit the contact form with an empty message and assess validation behavior. | P2 |
| COV-005 | R-005 | Verify newsletter behavior with valid, invalid, empty, and duplicate email addresses. | P3 |
| COV-006 | R-006 | Verify protected resource access, logout session invalidation, and access isolation between tester-owned accounts. | P1 |
| COV-007 | R-007 | Verify account creation and email ownership verification behavior. | P2 |
| COV-008 | R-008 | Verify cart persistence after login, logout, page refresh, and browser restart against the intended persistence policy. | P1 |
| COV-009 | R-009 | Verify quantities, subtotals, product removal, and total consistency across cart, checkout, and invoice. | P1 |
| COV-010 | R-010 | Verify exact search, partial search, non-existing products, category filtering, and brand filtering. | P2 |

Coverage IDs will be mapped to detailed test cases
during the test design phase.

## 8. Risk and Priority Summary

### 8.1 Risk Distribution

| Risk Level | Count | Percentage |
|---|---|---|
| Critical | 0 | 0% |
| High | 9 | 90% |
| Medium | 1 | 10% |
| Low | 0 | 0% |
| Total | 10 | 100% |

### 8.2 Test Priority Distribution

| Priority | Count | Percentage |
|---|---|---|
| P1 | 5 | 50% |
| P2 | 4 | 40% |
| P3 | 1 | 10% |
| Total | 10 | 100% |

### 8.3 Testing Order

**P1 – Highest Priority**

- R-001: Simulated payment flow.
- R-002: Shipping address validation.
- R-006: Authentication and authorization.
- R-008: Cart persistence.
- R-009: Order total integrity.

**P2 – Normal Priority**

- R-003: Pricing and promotions.
- R-004: Contact form validation.
- R-007: Email ownership verification.
- R-010: Product search and filtering.

**P3 – Lowest Priority**

- R-005: Newsletter subscription validation.

## 9. Deferred Product Risks

The following risks were identified during
exploratory testing but are deferred from the
initial 10-risk testing scope.

### DR-001 – Missing Order Tracking

- Risk: Users may be unable to monitor their
  order status after order confirmation.
- Potential Impact: Reduced customer confidence
  and increased customer support requests.
- Evidence: No visible order tracking
  functionality was observed.
- Status: Deferred — further assessment required.

### DR-002 – Missing Account Management

- Risk: Users may be unable to update personal
  and account information.
- Potential Impact: Outdated customer information
  and increased customer support workload.
- Evidence: No visible account management
  page was observed.
- Status: Deferred — further assessment required.

### DR-003 – Duplicate Order Submission

- Risk: Repeated order confirmation submissions
  may create duplicate orders.
- Potential Impact: Duplicate transactions
  and operational workload in a real store.
- Evidence: Not tested.
- Status: Deferred — order duplication may be
  difficult to verify without order history.

### Deferral Rationale

Initial testing prioritizes core transactional
flows, authentication, data integrity, cart
persistence, and product discovery.

Deferred risks remain valid product risks and
will be reconsidered in future testing iterations.

## 10. Testing Strategy

- Execute P1 tests before P2 and P3 tests.
- Apply positive and negative testing.
- Apply boundary value analysis and equivalence
  partitioning where appropriate.
- Validate data consistency across related modules.
- Maintain traceability between risks and test cases.
- Record test execution results.
- Investigate unexpected behavior before
  classifying it as a defect.
- Document confirmed defects in bug-reports.md.
- Reassess risks when new evidence becomes available.

## 11. Assumptions and Limitations

- Automation Exercise is a practice website.
- Payment processing is simulated.
- Only dummy payment information is used.
- Real payment processing is out of scope.
- Business impact is estimated using a real-world
  e-commerce scenario.
- Probability scores are evidence-based estimates,
  not statistical measurements.
- Formal business requirements are unavailable.
- Missing features are treated as potential
  product risks, not automatically as defects.
- Proposed test coverage does not represent
  completed test execution.
- Authentication and authorization testing is
  limited to tester-owned accounts and permitted
  application interactions.
- Risk scores and priorities may change as
  additional evidence becomes available.

## 12. References

- [Application Under Test](https://automationexercise.com/)
- [Exploratory Testing Flows](../test-design/flows.md)
- [Test Plan](test-plan.md)
- [Bug Reports](bug-reports.md)
