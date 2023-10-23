Session clearing tests
===========

For the following cases (1 to 2), you need to log in as the same user in two different browsers

**Number of test cases:** 3 

1 - Change the user password on the profile page
-----------------

Ensuring that the session is not cleared in the browser where the user changed the password, and ensuring that the session is cleared in the other browser 

### Test steps

1.  Login as the same user in two different browsers.
2.  Go to the profile page in browser 1.
3.  Change the user password on the profile page in browser 1
4.  Navigate to a different page in Adapt in browser 1, or refresh the page in browser 1
5.  Navigate to a different page in Adapt in browser 2, or refresh the page in browser 2

### Expected result

*   After the password is successfully changed, the session in browser 1 is not cleared
*   After the password is successfully changed, the session in browser 2 is cleared

2 - Change the password on the user management page
--------------------------------------

Ensuring that the session is not cleared in the browser where the user changed the password, and ensuring that the session is cleared in the other browser 

### Test steps

1.  Login as the same user (who has access to the user management page) in two different browsers.
2.  Go to the user management page in browser 1
3.  Filter the current user from the list of users
4.  Change the password for the current user
5.  Navigate to a different page in Adapt in browser 1, or refresh the page in browser 1
6.  Navigate to a different page in Adapt in browser 2, or refresh the page in browser 2

### Expected result

*   After the password is successfully changed, the session in browser 1 is not cleared
*   After the password is successfully changed, the session in browser 2 is cleared

For the following case, we need to log in as two different users, one of which has access to the user management page, in two different browsers
  
3 - User 1 changes the password for user 2
--------------------------------------

Ensuring that the session is cleared for user 1 after their password is changed by user 2

### Test steps

1.  Login as a user (user 1) in browser 1
2.  Login as another user (user 2) who has access to the user management page in browser 2
3.  Go to the the user management page in browser 2
4.  Filter user 1 in the list of users on the user management page
5.  Change the password for user 1
6.  Navigate to a different page in Adapt in browser 1, or refresh the page in browser 1
7.  Navigate to a different page in Adapt in browser 2, or refresh the page in browser 2

### Expected result

*   After the password is successfully changed for user 1, the session in browser 1 for user 1 is cleared
*   After the password is successfully changed for user 1, the session in browser 2 for user 2 is not cleared