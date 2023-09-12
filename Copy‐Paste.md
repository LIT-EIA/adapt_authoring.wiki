Copy-Paste - Copy and paste sections in and between courses
=========================================

**Number of test cases:** 15  
-------------------------------------------------

1 - Copy a component
-------------------------------------------------

Tests that you can copy a component.

### Test steps

1. Navigate to a course with existing content 
2. Navigate to a page structure 
3. Find a component you want to copy, please choose a component that contains assets at least once 
4. Click on the “  ” icon inside the component section and select “Copy” from the dropdown menu 

### Expected result
* Component data is copied to [virtual clipboard](https://esdc-edsc-adaptdev.canadacentral.cloudapp.azure.com/api/content/clipboard).
* An information popup is displayed with the message “Copied component to clipboard”.

-----------------------
2 - Cancel paste of component 
-------------------------------------------------

Tests that you can cancel paste of component if the wrong page was selected.

### Test steps

1. Navigate to your new or duplicated course 
2. Navigate to a page structure where you want to paste the component 
3. Click on the "Paste content" icon located in the top right toolbar 
4. Choose the desired position of the content but click the “Cancel” button 

### Expected result
* When clicking on the "Paste content" icon, valid paste buttons for the type of content (component) appear 
* If no empty block exists when clicking on the “  ” (Paste content) icon, a new empty block is created, and valid paste buttons appear 
* When clicking “Cancel” the paste buttons and cancel buttons are removed 
* Component data is preserved in [virtual clipboard](https://esdc-edsc-adaptdev.canadacentral.cloudapp.azure.com/api/content/clipboard)

-----------------------
3 - Paste a component  
-------------------------------------------------

Tests that you can paste the component information from the virtual clipboard to the current page.

### Test steps

1. Navigate to your new or duplicated course 
2. Navigate to a page structure where you want to paste the component 
3. Click on the "Paste content" icon located in the top right toolbar 
4. Choose the desired position of the content and click on its associated “Paste” button  

### Expected result
* When clicking on the "Paste content" icon, valid paste buttons for the type of content (component) appear 
* If no empty block exists when clicking on the “  ” (Paste content) icon, a new empty block is created, and valid paste buttons appear 
* The copied data appears on the page structure at right position 
* Component data is deleted from in [virtual clipboard](https://esdc-edsc-adaptdev.canadacentral.cloudapp.azure.com/api/content/clipboard)

-----------------------