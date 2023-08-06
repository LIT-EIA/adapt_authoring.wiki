Courses - Theme Editor
=========================================

**Number of test cases:** 12  

1 - Editing visible theme variables
------------------------

Test to ensure the user can make intended editable changes to the theme.
Test that users can edit certain themes.

### Test steps

1. Create a new course. Click Theme picker.
1. In the Base theme dropdown, select 'College@ESDC'.
1. Under Block Padding, change the option. Click Save.
1. Preview the course. Ensure the change has been applied.
1. Navigate back into Theme editor. Revert the theme variable.
1. Click 'Save'.
1. Preview the course and ensure the changes have been applied.
1. Repeat for each properties

### Expected result

* Editable themes will list a set of variables that can be edited.
  * Editable theme variables are determined within the theme plugin’s properties.
  * Changes in asset variables will be reflected in the course preview when changes have been saved.
* It is still possible to edit and save the “No preset” preset. The values of “No preset”.
   * Contrary to the name, “No preset” is still a “preset” in that it is the base theme. Edits made to the “No preset” is unique to the course.

2 - Saving a preset
------------------------

Test that presets can be saved and reused.

### Test steps

1. Create a new course. Navigate to Theme editor.
1. Select an editable Base theme. Check the value in the Preset dropdown.
1. Under the Settings section, alter some variables. Click Save as preset. 
1. With the field empty, click Ok.
1. Enter the name of a preset that already exists for that Base theme. Click Ok.
1. Give preset a unique title. Click Ok.
1. Preview the course and check the selected variables have been applied.
1. Go back to theme picker and refresh the page, making sure that the preset has been saved.

### Expected result

* Selecting an editable theme will show “No preset” in the Preset dropdown by default.
* Presets can be created from base themes and other presets.
  * Preset name must be unique.

8 - Variables are in export
------------------------

Test that preset variables are exported.

### Test steps

1. Create a new course. Navigate into Theme editor.
1. Change some options in the theme. Note down the edited variables and new values.
1. Click Save as preset. Enter a name and click Ok.
1. Click Save. Export the course.
1. In the exported folder, navigate to src -> theme -> [Base_theme_name] -> less -> zzzzz.
1. Open the file named 1-themeVariables.less. 
1. Check that the listed variables and values match those noted down in step (2).

### Expected result

* Preset values are exported alongside the Base theme in a file called 1-themeVariables.less.
  * Variables inside the file match those selected within the theme picker.
  * Only edited variables are shown in the file.

12 - Delete presets
------------------------

Test behaviour when deleting presets.

### Test steps

1. Create 2 courses (course 1 and 2). Apply the same theme and preset to these courses.
1. Navigate to Theme editor for course 1. Click Manage presets.
1. Click Delete preset next to the applied preset. Click No.
1. Click Delete preset again. Click Yes, then click Save. 
1. Navigate back into Theme editor. Attempt to find the preset.
1. Preview course 2. Check that the deleted theme is still applied.
1. Navigate back into Theme editor. Attempt to find the preset.
1. Click Save as preset. Use the same name as the deleted preset.

### Expected result

* Presets can be deleted.
* Courses using presets that were deleted will still have the colour scheme applied.
* Warning appears and explains that this can affect other courses using the preset.
