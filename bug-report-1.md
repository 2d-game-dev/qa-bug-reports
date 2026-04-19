# Bug Report: Guest Cart Items Lost After User Login

## Description
Guest users can add items to the cart successfully, but all items are lost after signing in or creating an account. This results in a poor user experience and potential loss of sales.

## Preconditions
- User is not logged in
- Website is accessible: https://demoblaze.com/

## Steps to Reproduce
1. Open the website: https://demoblaze.com/
2. Do not log in or sign up
3. Navigate to the "Phones" category
4. Select any product (e.g., "Sony xperia z5")
5. Click "Add to cart"
6. Confirm the product is added (alert message appears)
7. Log in or create a new account
8. Open the cart

## Actual Result
- Product is successfully added as a guest
- After login, the cart is empty and previously added items are lost

## Expected Result
- Items added as a guest should persist after login and appear in the user's cart

## Environment
- Website: https://demoblaze.com/
- Browser: Brave
- OS: Pop!_OS 24.04 LTS

## Severity
Medium – Impacts user experience and may lead to lost purchases

## Notes
- This behavior may discourage users from completing purchases
- Common e-commerce practice is to retain cart items across sessions
