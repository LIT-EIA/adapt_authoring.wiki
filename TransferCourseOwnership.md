Transfer course ownership
==========================

**Number of test cases:**   

1 - Transfer all courses from a source user to a destination user
-----------------------------

Test that a super admin can transfer all courses from a user to another user

### Test steps

1.  From the dashboard, click the 'User Management' menu at the top left corner.
2.  Select a user row in the list of users.
3.  Click on the "Transfer all courses ownership to" button associated to the user row.
4.  Select a user in the modal dropdown field.
5.  Click on the "Yes, I'm sure" button.

### Expected result
* A modal appears after the user clicks on the "Transfer all courses ownership to" button.
* The courses are successfully transferred from the source user to the destination user.
* The source user no longer has any courses in their own courses collection.
* The destination user has all the source user's previous courses in their own courses collection.
--------------------------------

2 - Transfer a single course from a source user to a destination user
-----------------------------

Test that a super admin can transfer all courses from a user to another user

### Test steps

1.  From the dashboard, click on the 'gear' icon of a course.
2.  Click on the "Transfer course ownership to" button.
3.  Select a user in the modal dropdown field.
4.  Click on the "Yes, I'm sure" button.

### Expected result
* A modal appears after the user clicks on the "Transfer course ownership to" button.
* The course is successfully transferred from the source user to the destination user.
* The source user no longer has the transferred course in their own courses collection.
* The destination user has the source user's previous course in their own courses collection.

-----------------------------
