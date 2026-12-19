
# E-commerce User Flows

**Project:** E-commerce QA
**Application:** Automation Exercise
**Website:** https://automationexercise.com/

---

## 1. Registration Flow

### Objective
Allow a new user to create an account on the website.

### Preconditions
- User is not logged in.
- User can access the Signup / Login page.

### Main Flow

**Step 1: Initial Sign Up**

1. User opens the Homepage.
2. User clicks Signup / Login.
3. The Signup form is displayed.
4. User enters Name.
5. User enters Email Address.
6. User submits the Signup form.
7. System redirects the user to the Account Information page.

**Step 2: Account Information**

8. System displays the Enter Account Information form.
9. User selects a Title (Mr. / Mrs.).
10. User enters a Password.
11. User can select Date of Birth (optional).
12. User can select Newsletter subscription (optional).

**Step 3: Address Information**

13. User enters First Name.
14. User enters Last Name.
15. User can enter Company (optional).
16. User enters Address.
17. User can enter Address 2 (optional).
18. User selects Country.
19. User enters State.
20. User enters City.
21. User enters Zipcode.
22. User enters Mobile Number.

**Step 4: Account Creation**

23. User clicks Create Account.
24. System creates the account successfully.
25. System redirects the user to the confirmation page.
26. "Account Created!" success message is displayed.
27. User clicks Continue.
28. System redirects the user to the Homepage.

### Required Fields

- Name
- Email
- Password
- First Name
- Last Name
- Address
- Country
- State
- City
- Zipcode
- Mobile Number

### Optional Fields

- Date of Birth
- Newsletter subscription
- Company
- Address 2

### Observed Behavior

- Registration consists of two stages.
- No email verification was observed.
- Account creation was successful.
- A confirmation message was displayed.
- Continue redirected the user to the Homepage.

### Potential Breakpoints

- Registering with an existing email.
- Submitting empty required fields.
- Entering an invalid email format.
- Entering an invalid password.
- Account creation failure.
- Incorrect redirection after account creation.

### Open Questions

- Is the user automatically logged in after registration?
- Does the system prevent duplicate email registration?
- Are all required fields validated correctly?

---

## 2. Login & Logout Flow

Status: Not explored yet.

## 3. Product Search Flow

Status: Not explored yet.

## 4. Product Page Flow

Status: Not explored yet.

## 5. Cart Flow

Status: Not explored yet.

## 6. Checkout Flow

Status: Not explored yet.

## 7. Contact Form Flow

Status: Not explored yet.

## 8. Newsletter Subscription Flow

Status: Not explored yet.
