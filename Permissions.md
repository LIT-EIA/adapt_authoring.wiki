Permissions Checklist
=========================================

**Course Creator Permissions**
This checklist serves as a guide to ensure the permissions feature functions correctly for users with the role of a course creator on Adapt. Please ensure the following criteria are met: 
- A course creator should be able to create, read, update, and delete their own courses. 
- A course creator should be able to update all the project settings of their own courses.
- A course creator should be able to update all the configuration settings of their own courses.
- A course creator should be able to pick a theme, save the theme as preset, and update the theme settings for their own courses.
- A course creator should be able to create, read, update, and delete their own pages, articles, blocks and components.
- A course creator's courses should function correctly (i.e. preview, publish and export function properly)
- A course creator should be able to read, update, and delete their shared courses. 
- A course creator should be able to update all the project settings of their shared courses.
- A course creator should be able to update all the configuration settings of their shared courses.
- A course creator should be able to pick a theme, save the theme as preset, and update the theme settings for their shared courses.
- A course creator's shared courses should function correctly (i.e. preview, import, export function properly)
- A course creator should not have access to read, update, delete, or preview a course or page created by another user unless that user has explicitly shared the course with them or shared with everyone. Exception: All courses can be previewed without special permissions or login on the internal network.
- A course creator has access to the copy-paste feature

**Accessibility Tester Permissions**

This checklist serves as a guide to ensure the permissions feature functions correctly for users with the role of an accessibility tester on Adapt. Please ensure the following criteria are met:

- An accessibility tester should be able to create, read, update, and delete their own courses. 
- An accessibility tester should be able to update all the project settings of their own courses.
- An accessibility tester should be able to update all the configuration settings of their own courses.
- An accessibility tester should be able to pick a theme, save the theme as preset, and update the theme settings for their own courses.
- An accessibility tester should be able to create, read, update, and delete their own pages, articles, blocks and components.
- An accessibility tester's courses should function correctly (i.e. preview, publish and export function properly)
- An accessibility tester should be able to read, update, and delete their shared courses. 
- An accessibility tester should be able to update all the project settings of their shared courses.
- An accessibility tester should be able to update all the configuration settings of their shared courses.
- An accessibility tester should be able to pick a theme, save the theme as preset, and update the theme settings for their shared courses.
- An accessibility tester's shared courses should function correctly (i.e. preview, import, export function properly)
- An accessibility tester has access to the copy-paste feature
- An accessibility tester has access to the courses that are created by another user and that are not shared 
- An accessibility tester should not have access to update, delete, or preview a course or page created by another user unless that user has explicitly shared the course with them or shared with everyone. Exception: All courses can be previewed without special permissions or login on the internal network.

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
6.  Perform a hard refresh on the current web page

### Expected result
* New courses can be created.
* If a course does not have a "Preview Image" set, then they are given the system's default image.
* The new course appears on "My courses" list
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
3.  Perform a hard refresh on the current web page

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
3.  Perform a hard refresh on the current web page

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
4.  Perform a hard refresh on the current web page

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
16 - Deleting an article
-------------------------------------------------

Tests that it is possible to delete an article.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click on a page
3.  Click on the delete icon of an article
4.  Cick on the "Yes" button in the confirmation modal that appears after clicking on the delete icon from the previous step
5.  Perform a hard refresh on the current web page

### Expected result
* The deleted article is no longer present in the page structure form
-----------------------
17 - Creating a block
-------------------------------------------------

Tests that it is possible to create a block.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click on a page
3.  Click on the "Add block" button that's inside an article card (Assuming that you have an article created, if not, create an article and then proceed with this step)
4.  Perform a hard refresh on the current web page

### Expected result
* A new block card appears within its associated article card

-----------------------
18 - Reading a block
-------------------------------------------------

Tests that it is possible to read a block.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click on a page
3.  Double click on a block

### Expected result
* The block settings screen is loaded with its proper contents without any error message
-----------------------
19 - Updating a block
-------------------------------------------------

Tests that it is possible to update a block.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click on a page
3.  Double click on a block
4.  Update all the fields on the block settings form
5.  Click save.

### Expected result
* The user is redirected to the page structure screen after save
* The changes made to the block settings form remain intact and are still visible on the page structure screen or when the user revisits the block settings form
-----------------------
20 - Deleting a block
-------------------------------------------------

Tests that it is possible to delete a block.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click on a page
3.  Click on the delete icon of a block
4.  Cick on the "Yes" button in the confirmation modal that appears after clicking on the delete icon from the previous step
5.  Perform a hard refresh on the current web page

### Expected result
* The deleted block is no longer present in the page structure form
-----------------------
21 - Creating a component
-------------------------------------------------

Tests that it is possible to create a component.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click on a page
3.  Click on the "Add component" button that's inside a block card (Assuming that you have a block created, if not, create a block and then proceed with this step)

### Expected result
* A new component card appears within its associated block card

-----------------------
22 - Reading a component
-------------------------------------------------

Tests that it is possible to read a component.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click on a page
3.  Double click on a component

### Expected result
* The component settings screen is loaded with its proper contents without any error message
-----------------------
23 - Updating a component
-------------------------------------------------

Tests that it is possible to update a component.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click on a page
3.  Double click on a component
4.  Update all the fields on the component settings form
5.  Click save.

### Expected result
* The user is redirected to the page structure screen after save
* The changes made to the component settings form remain intact and are still visible on the page structure screen or when the user revisits the copmonent settings form
-----------------------
24 - Deleting a component
-------------------------------------------------

Tests that it is possible to delete a component.

### Test steps

1.  From the dashboard, double click on a course.
2.  Double click on a page
3.  Click on the delete icon of a component
4.  Cick on the "Yes" button in the confirmation modal that appears after clicking on the delete icon from the previous step
5.  Perform a hard refresh on the current web page

### Expected result
* The deleted component is no longer present in the page structure form
-----------------------
25 - Can publish a course
-------------------------------------------------

Tests that it is possible to publish a course.

### Test steps

1.  From the dashboard, double click on a course.
2.  Click on the "Publish course" button

### Expected result
* A zip file of the course is downloaded
-----------------------
26 - Course creator can export a course
-------------------------------------------------

Tests that it is possible to export a course.

### Test steps

1.  From the dashboard, double click on a course.
2.  Click on the "Export source" button

### Expected result
* A zip file of the course is downloaded
-----------------------
27 - Has access to the create, read, update and delete functions for shared courses
-------------------------------------------------

Tests that it is possible to delete a component.

### Test steps

1.  Rerun all the test cases, but this time, use a shared course instead of one that you personally created for testing

### Expected result
* All of the cases should pass for a shared course
-----------------------
28 - Has access to the copy-paste feature
-----------------------------------------------

Tests that it is possible to use the copy-paste feature

Follow the test cases written here https://github.com/LIT-EIA/adapt_authoring/wiki/Copy%E2%80%90Paste


