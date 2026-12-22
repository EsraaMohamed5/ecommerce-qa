
# Network Inspection – Checkout Flow

## 1. Objective

Inspect HTTP requests, responses, status codes, and redirection behavior during the checkout and simulated payment flow.

## 2. Test Environment

- Application: Automation Exercise
- URL: https://automationexercise.com/
- Tool: Browser DevTools – Network Tab
- Test Date: December 22, 2026
- Test Type: Exploratory Network Inspection
- User State: Authenticated
- Payment Type: Simulated

## 3. Observed Requests

| ID | User Action | Method | Endpoint | Status Code |
|---|---|---|---|---|
| NET-001 | Proceed To Checkout | GET | /checkout | 200 OK |
| NET-002 | Place Order | GET | /payment | 200 OK |
| NET-003 | Pay and Confirm Order | POST | /payment | 503 Service Unavailable |
| NET-004 | Browser Refresh | POST | /payment | 302 Found |
| NET-005 | Automatic Redirect | GET | /payment_done/0 | 200 OK |

## 4. Response Analysis

### Checkout

- The checkout page was requested using GET.
- The server returned HTTP 200 OK.
- The response contained HTML.

### Payment Submission

- Payment submission generated a POST request.
- The initial submission returned HTTP 503.
- Refreshing the browser resubmitted the POST request.
- The second submission returned HTTP 302 Found.

### Redirection

The following response headers were observed:

| Header | Value |
|---|---|
| Content-Type | text/html; charset=utf-8 |
| Location | /payment_done/0 |
| Server | cloudflare |
| CF-Cache-Status | DYNAMIC |
| Vary | Cookie |
| X-Frame-Options | DENY |
| X-Content-Type-Options | nosniff |

The browser followed the redirect by sending a GET
request to /payment_done/0, which returned HTTP 200 OK.

## 5. Post/Redirect/Get Pattern

The successful submission followed the
Post/Redirect/Get (PRG) pattern:

POST /payment
    -> 302 Found
    -> GET /payment_done/0
    -> 200 OK

This pattern separates form submission from result
retrieval and reduces the risk of accidental form
resubmission when refreshing the confirmation page.

## 6. Observed Availability Issue

### Actual Behavior

The initial payment submission returned HTTP 503
Service Unavailable.

The application displayed:

"This website is under heavy load (queue full)"

### Expected Behavior

The application should process the simulated payment
and display the order confirmation page.

### Business Impact

The initial failure interrupted the checkout flow
and prevented immediate order confirmation.

### Investigation Status

- Observed once during this inspection.
- The subsequent submission succeeded.
- The error message reported server overload.
- The actual root cause was not independently verified.
- Further investigation is required.

## 7. Functional Verification

Following the successful redirection:

- The order confirmation page was displayed.
- The "Order Placed!" message was visible.
- The success message was displayed.
- The "Download Invoice" button was available.

## 8. Identified Risks

- Temporary service unavailability during checkout.
- Potential duplicate order submission when a POST
  request is resubmitted after an uncertain failure.

Duplicate order creation was not confirmed.

## 9. Limitations

- Server-side logs and database records are unavailable.
- Duplicate order prevention was not verified.
- The initial order creation status remains unknown.
- No load or stress testing was performed.
- Real payment processing is outside the test scope.

## 10. Conclusion

The checkout and simulated payment flow was
successfully inspected at the HTTP and UI levels.

An initial service availability failure was observed,
followed by successful POST resubmission, redirection,
and order confirmation.

Network Inspection Status: Completed.
