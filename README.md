# QA Portfolio: E-commerce Store

Testing work on [Automation Exercise](https://automationexercise.com/), a public practice store with a documented API on the same domain.

I am Esraa Mohamed, a QA engineer. This repository is the record of how I test: what I chose to test and why, the cases I designed, the bugs I found, and the automation I built on top of them.

## The product under test

- Store: https://automationexercise.com/
- API documentation: https://automationexercise.com/api_list
- In scope: sign up, login, product search, product page, cart, checkout, contact form, API endpoints
- Out of scope: real payments, admin pages, the mobile apps, load testing of the live site

## Where things live

| Path | What it holds |
| --- | --- |
| `docs/test-plan.md` | Scope, approach, environments, exit criteria |
| `docs/risk-map.md` | The flows, what can break in each, how it is covered |
| `docs/bug-reports.md` | Bugs found, with steps, expected and actual |
| `test-design/flows.md` | The flows as I walked them |
| `test-design/cases.md` | Designed test cases, from week 2 |
| `api/` | Postman collection and API notes, from week 3 |
| `automation/` | Selenium + TestNG framework, from week 4 |
| `performance/` | Load test plan and results, from week 6 |

## Progress

| Week | Focus | Deliverable | Status |
| --- | --- | --- | --- |
| 1 | Fundamentals and risk | Risk map, test plan v0, flow inventory | in progress |
| 2 | Test design | 30 test cases, 5 bug reports | planned |
| 3 | API testing | Postman collection, API bug reports | planned |
| 4 | Automation structure | Selenium + TestNG framework, CI | planned |
| 5 | API automation | API tests in CI, Playwright smoke test | planned |
| 6 | Performance | Load test report with p95 | planned |
| 7 | Working practice | Test summary, SQL checks | planned |
| 8 | Portfolio | Final pass and walkthrough | planned |

## How to read this repository

Start with `docs/test-plan.md`, then `docs/risk-map.md` to see why those areas come first. `docs/bug-reports.md` shows what I found and how I reported it. From week 4 the repository also holds code that runs in CI.

## Contact

- LinkedIn: https://www.linkedin.com/in/esraa-mohamed-146692248
