# Welcome to the array_tools wiki!
[[images/array_tools-intro.jpg]]

## What's Array tools ?
Array tools is an addon for Blender 2.80+ to create array with random options. Mix translation, scale and rotation array in any direction.

## Why using this addon, Blender has already an array modifier ?
True but for rotation array, the modifier isn't handy. Have you ever tried to create a spiral stairs?
Plus, there's no way for scale.


## How to install the addon ?
(remove any previous version)
* download the files (download zip)
* in Blender, go to edit > user preferences > add-ons > install... and select the zip file
* check the array_tools tab


## How it works
* In object mode, select the reference object for array.
* In the sidebar, look for ArrayTools tab
* click on the start button
[[images/array_tools-start.jpg]]

From here, users have many options :

[[images/array_tools-parts.jpg]]

### Increase (or decrease if count is upper than two : original + copy) number of objects
[[images/array_tools-count.jpg]]

Note : the location of a new object depends on the last mode used (offset or global). 

### Change for duplicate or copy
[[images/array_tools-copy.jpg]]
Check this if you want only copy(s) of your object

### Change the translation offset or global distance between objects
[[images/array_tools-tr.jpg]]

Offset is the distance between each element.
Global is the distance between the original and the last element.
Change one and the other will be update.

### Add pivot
[[images/array_tools-pivot.jpg]]

Select any element to be used as pivot (avoid the array copy).

### Change the scale offset or global
[[images/array_tools-sc.jpg]]

Offset is the scale of the first copy
Global is the scale of the last copy

### Change the rotation offset or global
[[images/array_tools-rot.jpg]]
Use one of the three buttons for a quick 360°.
Offset is the rotation of the first copy.
Global is the rotation of the last copy.

Note : if no pivot is selected, origin of the objects is used instead.

### Add random
Use the simple mode to add random to all axis.

[[images/array_tools_op_simp.jpg]]

Or the advanced one.

[[images/array_tools-op-adv.jpg]]

Don't forget to click the "done!" button to validate your choices.
