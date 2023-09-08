Permissions Checklist
=========================================

This checklist serves as a guide to ensure the permissions feature functions correctly for users with the role of a course creator on Adapt. Please ensure the following criteria are met: 
1)	A course creator should be able to create, read, update, and delete their own courses. 
2)	A course creator should be able to update all the project settings of their own courses.
3)	A course creator should be able to update all the configuration settings of their own courses.
4)	A course creator should be able to pick a theme, save the theme as preset, and update the theme settings for their own courses.
5)	A course creator should not have access to read, update, delete, or preview a course or page created by another user unless that user has explicitly shared the course with them or shared with everyone.

**Number of test cases:**   
-------------------------------------------------

1 - Creating a course
-------------------------------------------------

Tests that it is possible to create a valid course.

### Test steps

1.  From the dashboard, click 'Add New Course'.
2.  Under "Preview image", click Select an asset.
3.  Select an asset. Click Done.
4.  Enter a new course title, and some body text.
5.  Click Save.

### Expected result
* New courses can be created.
* If a course does not have a "Preview Image" set, then they are given the system's default image.
-----------------------