Copy-Paste - Copy and paste sections in and between courses
=========================================

**Number of test cases:** 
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
4 - Modify the new component  
-------------------------------------------------

Tests that you can modify the component pasted on the current page without affecting the original content.

### Test steps

1. Enter the edit page of the new component 
2. Change some of the content and assets 
3. Save 
4. Return to the original component and ensure that the modifications have had no effect on it. 

### Expected result
* The new component can be edited independently from its source component 
* Assets have been duplicated and can be modified independently 

-----------------------
5 - Test the course  
-------------------------------------------------

Tests that the copied component is included in the course build. 

### Test steps

1. Navigate to a course with existing content and click “Preview Course” 
2. Navigate to the page that contains the new component  
3. Make sure the component is being displayed in the course with the right configurations 

### Expected result
* The new component is being displayed in the course at the right position 
* The displayed component shows the modifications done after the paste action 
* The component is displayed in the course with the right configurations  

-----------------------
6 - Copy a block
-------------------------------------------------

Tests that the copied component is included in the course build. 

### Test steps

1. Navigate to a course with existing content 
2. Navigate to a page structure   
3. Find a block you want to copy, please choose a block that contains assets at least once 
4. Click on the “gear” icon inside the block section and select “Copy” from the dropdown menu 

### Expected result
* Block data is copied to [virtual clipboard](https://esdc-edsc-adaptdev.canadacentral.cloudapp.azure.com/api/content/clipboard) 
* An information popup is displayed with the message “Copied block to clipboard”  

-----------------------