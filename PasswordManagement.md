Password Management
==========================

The test cases need to be done on the following pages:

- Password Reset page (e.g. https://esdc-edsc-adaptdev.canadacentral.cloudapp.azure.com/#user/reset/_resettoken)
- User profile (e.g. https://esdc-edsc-adaptdev.canadacentral.cloudapp.azure.com/#user/profile)
- User management/Add a user (e.g. https://esdc-edsc-adaptdev.canadacentral.cloudapp.azure.com/#userManagement/addUser)
- User management/ Change password modal (e.g. https://esdc-edsc-adaptdev.canadacentral.cloudapp.azure.com/#userManagement)

(Note: Need to test these test cases on the Reset password modal that appears on the dashboard page that prompts the user to change their password)

**Number of test cases:** 

1 - Test that password requirement list is updated correctly
-----------------------------

Test that under the password field, there are 4 requirements listed (i.e. One special character, One number, One uppercase letter, and 8 characters) and these requirements are marked as checked or unchecked depending on the characters entered in the field. Also make sure that the requirements listed are accessible. 

### Test steps
_(Note: The following test cases must be done in both the obscured password field and the password text field)_

1. Enter a special character in the password field
2. Enter a number in the password field
3. Enter an uppercase letter in the password field
4. Enter at least 8 characters in the password field
5. Remove a character in the password field (reduce the length of the password to under 8 characters)
6. Remove all uppercase letters in the password field
7. Remove all numbers in the password field
8. Remove all special characters in the password field

### Expected result

*  Entering a special character in the password field will mark the "One special character" requirement as checked
*  Entering a number in the password field will mark the "One number" requirement as checked
*  Entering an uppercase letter in the password field will mark the "One uppercase letter" requirement as checked
*  Entering at least 8 characters in the password field will mark the "8 characters" requirement as checked
*  Removing all special characters in the password field will mark the "One special character" requirement as unchecked
*  Removing all numbers in the password field will mark the "One number" requirement as unchecked
*  Removing all uppercase letters in the password field will mark the "One uppercase letter" requirement as unchecked
*  Reducing the length of the password to under 8 characters will mark the "8 characters" requirement as unchecked
*  Screen readers (e.g. NVDA, VoiceOver) read the changes in the requirement checklist 
*  Screen readers reads the number of requirements that are fulfilled  (e.g. 1 out of 4 requirements are fulfilled)

--------------------------------

2 - Test that validation works
-----------------------------

Test that password field is validated properly.

### Test steps

1.  Enter a password that does not fulfill all of the requirements listed in the previous test case (i.e. One special character, One number, One uppercase letter, and 8 characters) and then submit the form
2.  Enter a password that fulfills all of the requirements listed in the previous test case and then submit the form

### Expected result

*   The form will not submit with a password that does not fulfill all of the requirements
*   If validation fails, the form will display an error message next to the password field asking the user to make the password stronger with more capital letters, more numbers and special characters
*   The form will not display an error message next to the password field if the user enters a password that fulfills all of the requirements

--------------------------------

3 - Test that confirmation works
-----------------------------

Test that the "confirm password" field appears under the password field and that it is validated properly.

### Test steps

1.  Enter a "confirm password" that does not match the password and then submit the form
2.  Enter a "confirm password" that matches the password and then submit the form

### Expected result

*  The form will not submit with a "confirm password" that does not match the password
*  If validation fails, the form will display an error message next to the "confirm password" field
*  The form will not display an error message next to the "confirm password" field if the user enters a "confirm password" that matches the password

--------------------------------

4 - Test that reveal password button works
-----------------------------

Test that the eye icon is shown when a user enters a password or a "confirm password" and the user can see the password/"confirm password" in text or obscured form by toggling the eye/crossed-eye icon.

### Test steps

1.  Enter a password in the password/"confirm password" field
2.  Toggle the eye/crossed-eye icon
3.  Empty the password/"confirm password" field

### Expected result

*   The eye icon appears when a user enters a password in the password/"confirm password" field
*   The password/"confirm password" text form is shown when the eye icon is clicked
*   The crossed-eye icon is shown and the eye icon is hidden when the eye icon is clicked
*   The password/"confirm password" is obscured when the crossed-eye icon is clicked
*   The eye/"cross-eye" icons are hidden when the password/"confirm passowrd" field is emptied 

--------------------------------

5 - Test that the blocklist works
-----------------------------

Test that the user cannot set a password that is part of the blocklist (e.g. ***REMOVED***) 

### Test steps

1.  Enter ***REMOVED*** as a new password
2.  Enter ***REMOVED*** as a new password

### Expected result

*   An error message will be shown next to the password field telling the user that the password ***REMOVED*** is too common and the password will not be saved
*   ***REMOVED*** is successfully saved because it is not part of the blocklist (for now)

--------------------------------

6 - Test that the other fields are recorded properly
-----------------------------

Test that the other fields (if any) in a form that has the password/"confirm password" fields are recorded properly.

### Test steps

1.  Go to the User Profile page and change the first name, last name and email and set a new password 
2.  Go to the User Management/Add user page and fill in the form

### Expected result

*  The user's first name, last name, email and password are recorded properly after successfully submitting the User Profile form
*  The new user is added after successfully submitting the User Management/Add user form

--------------------------------

7 - Test that the sr-only fields works good
-----------------------------

Test that the sr-only fields are only visible to screen readers (e.g. NVDA, VoiceOver) and not visible in the UI

### Test steps

1.  Turn on a screen reader and press the tab key to focus on sr-only elements

### Expected result

*   The screen reader is able to detect the sr-only element and that element is not visible in the UI

--------------------------------