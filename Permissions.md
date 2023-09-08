Permissions Checklist
=========================================

This checklist serves as a guide to ensure the permissions feature functions correctly for users with the role of a course creator on Adapt. Please ensure the following criteria are met: 
- A course creator should be able to create, read, update, and delete their own courses. 
- A course creator should be able to update all the project settings of their own courses.
- A course creator should be able to update all the configuration settings of their own courses.
- A course creator should be able to pick a theme, save the theme as preset, and update the theme settings for their own courses.
- A course creator should be able to create, read, update, and delete their own pages, articles, blocks and components.
- A course creator's courses should function correctly 
- A course creator should be able to read, update, and delete their shared courses. 
- A course creator should be able to update all the project settings of their shared courses.
- A course creator should be able to update all the configuration settings of their shared courses.
- A course creator should be able to pick a theme, save the theme as preset, and update the theme settings for their shared courses.
- A course creator's shared courses should function correctly 
- A course creator should not have access to read, update, delete, or preview a course or page created by another user unless that user has explicitly shared the course with them or shared with everyone.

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

2 - Reading a course
-------------------------------------------------

Tests that it is possible to read a valid course.

### Test steps

1.  From the dashboard, double click on a course.

### Expected result
* The course page is loaded with its proper contents (i.e. asset, title, body text, etc.) without any error message
-----------------------

3 - Updating a course
-------------------------------------------------

Tests that it is possible to update a valid course.

### Test steps

1.  From the dashboard, double click on a course.
2.  Change one or many fields of the course (e.g. title, description, asset, etc.)
3.  Click save.

### Expected result
* The changes made to the course are reflected on the course preview and the course's published version

-----------------------
4 - Deleting a course
-------------------------------------------------

Tests that it is possible to delete a valid course.

### Test steps

1.  From the dashboard, click on the delete icon of course.
2.  Click on "Yes" in the confirmation modal that appears after clicking on the delete icon

### Expected result
* The deleted course no longer appears on "My courses" page and on "Shared courses" page (if the course was shared)

-----------------------
5 - Updating project settings of a course
-------------------------------------------------

Tests that it is possible to update all the project settings of a valid course.

### Test steps

1.  From the dashboard, double click on a course.
2.  Click on the "Project settings" menu.
3.  Change all the fields in the "Project settings" form.
4.  Click save.

### Expected result
* The user is redirected to the course's edit page after save
* The changes made to the project settings' form remain intact and are still visible when the user revisits the form

-----------------------
6 - Updating configuration settings of a course
-------------------------------------------------

Tests that it is possible to update all the configuration settings of a valid course.

### Test steps

1.  From the dashboard, double click on a course.
2.  Click on the "Configuration settings" menu.
3.  Change all the fields in the "Configuration settings" form.
4.  Click save.

### Expected result
* The user is redirected to the course's edit page after save
* The changes made to the configuration settings' form remain intact and are still visible when the user revisits the form

-----------------------
7 - Picking a theme for a course
-------------------------------------------------

Tests that it is possible to pick a theme for a valid course.

### Test steps

1.  From the dashboard, double click on a course.
2.  Click on the "Theme picker" menu.
3.  Change all the fields in the form.
4.  Click save.

### Expected result
* The user is redirected to the course's edit page after save
* The changes made to the theme picker's form remain intact and are still visible when the user revisits the form

-----------------------
8 - Saving a theme preset for a course
-------------------------------------------------

Tests that it is possible to save a theme preset for a valid course.

### Test steps

1.  From the dashboard, double click on a course.
2.  Click on the "Theme picker" menu.
3.  Click on "Save as preset".
4.  Enter a name in the popup modal that appears after clicking on "Save as preset".
5.  Click "Ok" after entering the name.


### Expected result
* A new preset appears in the "Preset" dropdown field in the theme picker form

-----------------------
9 - Creating a page for a course
-------------------------------------------------

Tests that it is possible to create a page for a valid course.

### Test steps

1.  From the dashboard, double click on a course.
2.  Click on the "Add page" button.

### Expected result
* A new course card appears on the course form 

-----------------------
10 - Reading a page
-------------------------------------------------

Tests that it is possible to read a valid page.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click a page in the course form

### Expected result
* The page structure screen is loaded with its proper contents without any error message

-----------------------
11 - Updating a page for a course
-------------------------------------------------

Tests that it is possible to update a page for a valid course.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click a page in the course form
3.  Double click on the first card that contains the page title in the form
4.  Update all the fields in the page settings form
5.  Click save.

### Expected result
* The user is redirected to the page structure screen after save
* The changes made to the page settings form remain intact and are still visible when the user revisits the form
-----------------------
12 - Deleting a page for a course
-------------------------------------------------

Tests that it is possible to delete a page for a valid course.

### Test steps

1.  From the dashboard, double click on a course.
2.  Click on the delete icon of a page
3.  Click on "Yes" button in the confirmation modal
4.  Perform a hard refresh on the current web page

### Expected result
* The deleted course page is no longer present in the course edit form
-----------------------
13 - Creating an article
-------------------------------------------------

Tests that it is possible to create an article.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click on a page
3.  Click on the "Add article" button

### Expected result
* A new article card appears on the page structure form
-----------------------
14 - Reading an article
-------------------------------------------------

Tests that it is possible to read an article.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click on a page
3.  Double click on an article

### Expected result
* The article settings screen is loaded with its proper contents without any error message
-----------------------
15 - Updating an article
-------------------------------------------------

Tests that it is possible to update an article.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click on a page
3.  Double click on an article
4.  Update all the fields on the article settings form
5.  Click save.

### Expected result
* The user is redirected to the page structure screen after save
* The changes made to the article settings form remain intact and are still visible on the page structure screen or when the user revisits the article settings form
-----------------------