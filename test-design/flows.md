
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

## Objective
Allow registered users to log in and log out of their accounts.

## Preconditions

- User has an existing account.
- User can access the Homepage.

## Main Flow – Login

1. User opens the Homepage.
2. User clicks Signup / Login.
3. Login form is displayed on the same page as Signup.
4. User enters the registered Email.
5. User enters the Password.
6. User clicks Login.
7. System validates the credentials.
8. System successfully logs in the user.
9. User is redirected to the Homepage.
10. Registered user's Name is displayed in the Header.
11. Logout and Delete Account options are visible.

## Alternative Flow – Invalid Credentials

1. User opens the Signup / Login page.
2. User enters an unregistered Email or incorrect Password.
3. User clicks Login.
4. System displays an error message indicating invalid credentials.

## Main Flow – Logout

1. Logged-in user clicks Logout.
2. System logs out the user.
3. User is redirected away from the authenticated session.
4. User can access the Signup / Login page.
5. User can log in again using registered credentials.

## Observed Behavior

- Login and Signup forms are displayed on the same page.
- Login requires Email and Password.
- Valid credentials allow successful login.
- Invalid email or password displays an error message.
- Registered user's Name is displayed in the Header.
- Logout option is available.
- Delete Account option is available.
- User can log in again after logout.
- After logout, clicking the browser Back button displays the previous account page.
- Attempting a purchase after logout requires the user to sign in again.

## Potential Breakpoints

- Login with an unregistered email.
- Login with an incorrect password.
- Submitting empty login fields.
- Logout does not properly end the session.
- Logged-out users can access protected account pages.

## Open Questions

- Does refreshing the previous account page after logout require login?
- Does the system prevent access to protected pages after logout?
- Does Delete Account require confirmation?
## 3. Product Search Flow

## Objective
Allow users to search for products from the Products page.

## Preconditions
- User can access the website.
- Products page is available.

## Main Flow

1. User opens the Homepage.
2. User navigates to the Products page.
3. Products page is displayed.
4. User clicks the Search input field.
5. User enters a product name or keyword.
6. User clicks the Search icon to submit the query.
7. System processes the search request.
8. System displays the matching products.

## Observed Behavior

- Search functionality is available on the Products page.
- Search requires clicking the Search icon to submit the query.
- Search results do not appear automatically while typing.
- Submitting an empty search displays all products.

## Potential Breakpoints

- Searching for a product that does not exist.
- Searching using an incomplete product name.
- Searching with special characters.
- Search results do not match the entered keyword.
- Search icon does not submit the query.

## Open Questions

- Does search support partial product names?
- Does search ignore uppercase and lowercase differences?
- What happens when no matching products are found?

## 4. Product Page Flow


# Product Listing & Product Details Flow

## Objective

Allow users to browse products, filter products,
view product details, select quantities, and write reviews.

## Preconditions

- User can access the website.
- Products are available on the website.

## Main Flow

1. User opens the Homepage.
2. User navigates to the Products page.
3. System displays the available products.
4. User browses products or filters by Category or Brand.
5. User selects a product.
6. User clicks View Product.
7. System displays the Product Details page.
8. User views the product information.
9. User can adjust the product quantity.

## Product Listing Page – Observed Behavior

- Products can be filtered by Category and Brand.
- Search functionality is available.
- A 50% Flash Sale promotion is displayed.
- Each product card displays the product name and price.
- Hovering over a product displays an overlay with
  an Add to Cart button.
- Each product card has a View Product option.

## Product Details Page – Observed Behavior

The following product information is displayed:

- Product Name
- Category
- Availability
- Condition
- Brand
- Price
- Quantity field

Users can adjust the product quantity.

## Product Review

The Product Details page contains a Write Your Review
section with the following fields:

- Name
- Email
- Review
- Submit button

## Potential Breakpoints

- Category or Brand filters return incorrect products.
- Product information is missing or incorrect.
- Product price differs between the listing and details pages.
- View Product opens incorrect product details.
- Product quantity accepts zero or negative values.
- Product quantity accepts invalid characters.
- Advertised Flash Sale discount is not applied.
- Review form accepts invalid or empty fields.
- Review submission fails.

## Open Questions

- Is there a maximum allowed product quantity?
- Can users enter zero or negative quantities?
- Is the advertised 50% discount applied correctly?
- Are all review fields required?
- Is the review email format validated?
- Can guests submit product reviews?
- Is the submitted review displayed on the product page?

## 5. Cart Flow


# 5. Shopping Cart Flow

## Objective

Allow users to review products added to the shopping cart,
view product quantities and prices, remove products,
and proceed to checkout.

## Preconditions

- User can access the website.
- At least one product is available.

## Main Flow

1. User opens the Homepage.
2. User navigates to the Products page.
3. User selects a product.
4. User adds the product to the cart.
5. System adds the product successfully.
6. User opens the Cart page.
7. System displays the products added to the cart.
8. User reviews product details, prices, and quantities.
9. System calculates the total price.
10. User clicks Proceed To Checkout.

## Cart Page – Observed Behavior

- Added products are displayed in separate rows.
- Each product row displays:
  - Product Description
  - Product Price
  - Quantity
  - Total Price
- A delete button is available for each product.
- Users cannot modify product quantities directly
  from the Cart page.
- Total Price is calculated correctly
  based on product price multiplied by quantity.
- Proceed To Checkout button is available.

## Cart Persistence

- Guest users can add products without logging in.
- Previously added products remain in the cart
  after the user logs in.

## Potential Breakpoints

- Product cannot be added to the cart.
- Incorrect product information is displayed.
- Incorrect product price is displayed.
- Total price is calculated incorrectly.
- Product quantity is displayed incorrectly.
- Delete button does not remove the selected product.
- Cart does not update after removing a product.
- Cart items disappear unexpectedly after login.
- Checkout button does not work.

## Open Questions

- Can users increase or decrease quantity
  from the Product Details page before adding to cart?
- Does the cart display an appropriate empty state?
- Does deleting the last product display an empty cart?
- Are multiple products calculated correctly in the cart?

## 6. Checkout Flow

Status: Not explored yet.

## 7. Contact Form Flow

Status: Not explored yet.

## 8. Newsletter Subscription Flow

Status: Not explored yet.
