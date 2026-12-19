# Test Plan: Automation Exercise store

Version 0.1 | 19 December 2026 | Esraa Mohamed

## 1. Scope

In scope: sign up, login, product search, product page, cart, checkout, contact form, and the public API endpoints listed at https://automationexercise.com/api_list.

Out of scope: real payments (the store takes none), admin pages, mobile apps, and load testing of the live site.

## 2. Why these areas come first

[Three lines from the risk map: which flow scored highest, which is cheapest to test, and what you would drop if you had one day.]

## 3. Approach

1. Explore the store and list the flows in `test-design/flows.md`.
2. Score each flow in `docs/risk-map.md`.
3. Design cases for the highest scores first.
4. Test the API separately with Postman.
5. Automate the stable, repeated paths.
6. Load test a local copy, never the live site.

## 4. Environments

- Browser: Chrome, latest version
- Widths: 390 px and 1280 px
- API client: Postman
- Test data: one throwaway account per run, deleted after

## 5. Entry and exit criteria

Entry: the flow list exists and the risk map is scored.

Exit: every risk scored 6 or above has at least one executed test; no open Critical bug on checkout; every bug report has steps, expected and actual.

## 6. What this plan does not claim

No production data, no real payments, and no load testing of a site I do not own.
