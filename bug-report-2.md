# Bug Report: User Session Not Persisted When Navigating via Navbar

## Description
After a successful login, navigating to the Home page using the navbar causes the user session to reset, requiring re-authentication. However, refreshing the page or staying on the current page does not break the session.

## Preconditions
- User has valid login credentials
- Website is accessible: https://practice.qabrains.com/
- User is on the login page

## Steps to Reproduce
1. Open the website: https://practice.qabrains.com/
2. Enter the provided credentials:
   - Email: qa_testers@qabrains.com
   - Password: Password123
3. Click "Login"
4. Confirm successful login message appears
5. Click "Home" from the navigation bar

## Actual Result
- User is redirected to a page requiring login again
- Session is not maintained when navigating via navbar

## Expected Result
- User session should persist across navigation until the user explicitly logs out

## Environment
- Website: https://practice.qabrains.com/
- Browser: Brave / Chrome
- OS: Windows 11 Home

## Severity
Medium – Affects core functionality and user experience

## Priority
Medium – Impacts usability and navigation flow

## Additional Observations
- Refreshing the page after login maintains the session
- Session only breaks when navigating via navbar
- Only pre-filled credentials appear to work, which may indicate limited or hardcoded authentication logic
