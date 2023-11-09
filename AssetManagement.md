Asset Management
==========================

**Number of test cases:** 9  

1 - Uploading a new asset
-----------------------------

Tests that you can upload a new asset

### Test steps

1.  Navigate to asset management
2.  Click Upload new asset
3.  Enter a title, description, tag and select a file
4.  Click save

### Expected result

*   Taken back to asset management page, asset is visible.

2 - Uploading a hidden (private) asset
------------------------

Tests that it is possible to upload an asset that is hidden from the library.

### Test steps

1.  Navigate to asset management
2.  Click Upload new asset
3.  Enter a title, description, tag and select a file
4.  Select the "Hide from asset library" checkbox
5.  Click save
6.  Repeat step 2 to 5 but directly from a course

### Expected result

*   Taken back to asset management page, asset is visible.
*   On different accounts, asset is not visible

3 - Editing an asset
------------------------

Tests that it is possible to edit an asset.

### Test steps

1.  Click on the asset that's just been uploaded
2.  Click edit
3.  Rename the file and click save
4.  Ensure the renamed asset is visible in the asset list
5.   Click on the asset again
6.   Click edit
7.   Add the "Hide from asset library" checkbox
8.   Ensure the asset is now hidden

### Expected result

Assets can be renamed. Assets can be toggled between hidden and not hidden

4 - Searching by name
-------------------------

Ensures its possible to search for an asset by name.

### Test steps

1.  On the asset page, enter the name of an asset
2.  Add a combination of other filters

### Expected result

*   Assets can be filtered by name.
*   The assets shown on the screen match the various filters applied. For example, if I filter by type "Test" and by name "Hello", then all the assets shown on the screen must have a name that contains the keyword "Hello" and of type "Test"

5 - Searching by file type
------------------------------

Test that user can filter assets by file type.  
Requires an asset of each available filter type to have been uploaded.

### Test steps

1.  Click a file toggle. Check that only image type assets are shown.
2.  Toggle off the filter.
3.  Repeat for each toggle individually.
4.  Add a combination of other filters

### Expected result

*   Enabling a toggle will show that asset type.
    *   When entering asset management, all asset type toggles will be off, and all assets (excluding deleted assets) will be shown.
*   The assets shown on the screen match the various filters applied. For example, if I filter by type "Test" and by name "Hello", then all the assets shown on the screen must have a name that contains the keyword "Hello" and of type "Test"

6 - Searching by tags
-------------------------

Ensures that assets can be filtered by the current user's assets.

### Test steps

1.  Click on search by tag
2.  Select a tag
3.  After checking the results are as expected, select another tag
4.  Check the results again, and remove the tags by clicking the 'X'
5.  Add a combination of other filters

### Expected result

*   Assets can be filtered by one or more tags.
*   The assets shown on the screen match the various filters applied. For example, if I filter by tag "Test" and by name "Hello", then all the assets shown on the screen must have a name that contains the keyword "Hello" and associated with the tag "Test"

7 - Searching by "My Assets"
-------------------------

Ensures that tags can be used to filter assets.

### Test steps

1.  Click on the "My Assets" toggle
2.  Add a combination of other filters

### Expected result

*   The assets displayed on the screen all belong to the current user.
*   The assets shown on the screen match the various filters applied. For example, if I filter by type "Test" and by name "Hello" and by "My assets", then all the assets shown on the screen must have a name that contains the keyword "Hello" and of type "Test" and the assets belong to the current user

8 - Searching by "Hidden Assets"
-------------------------

Ensures that hidden assets can be filtered.

### Test steps

1.  Click on the "Hidden Assets" toggle
2.  Add a combination of other filters

### Expected result

*   The assets displayed on the screen are all hidden assets.
*   The assets shown on the screen match the various filters applied. For example, if I filter by type "Test" and by name "Hello" and by "Hidden Assets", then all the assets shown on the screen must have a name that contains the keyword "Hello" and of type "Test" and that are hidden.

9 - Filters are persisted
-------------------------

Ensures that applied filters on the assets are persisted on page return.

### Test steps

1.  Apply a combination of filters on the Asset Management screen
2.  Click on the global menu icon (top left corner of the screen) and go to the "Dashboard" page
3.  Click on the global menu icon (top left corner of the screen) again and go back to the "Asset Management" page
4.  Remove some filters, and then repeat step 2 and 3

### Expected result

*   The assets shown on the screen match the various filters applied. For example, if I filter by type "Test" and by name "Hello" and by "Hidden Assets", then all the assets shown on the screen must have a name that contains the keyword "Hello" and of type "Test" and that are hidden.
*   When the user changes page and returns to the asset management page, the filters applied before are persisted (i.e. If I have applied the "My Assets" and "Hidden Assets" filters, when I go back to the "Asset Management" page, the toggles for those filters will still be shown as "on"/"selected")
*   The current user can remove filters. On page return, the removed filters are no longer persisted

10 - Super Admin and Content Manager can access all hidden assets
-------------------------

Ensures that a Super Admin and a Content Manager can view all the hidden assets

### Test steps

1.  Login as a user who is not a Super Admin nor a Content Manager
2.  Upload assets to Adapt and set those assets as hidden/private
3.  Go to another browser (or clear the session on the current browser) and login as a Super Admin
4.  Go to the Asset Management page
5.  Go to another browser (or clear the session on the current browser) and login as a Content Manager
6.  Go to the Asset Management page

### Expected result

*   Super Admin can view the hidden assets on the Asset Management page
*   Content Manager can view the hidden assets on the Asset Management page