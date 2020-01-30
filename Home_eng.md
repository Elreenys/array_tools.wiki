# Welcome to the array tools wiki!

![](images/array_tools-intro.jpg)

# Table of contents :

#### [Introduction](#-introduction)  
> - What's array tools ?
> - Why using this addon, Blender has already an array modifier ?
#### [1- Installation](#1--installation)
#### [2 - How it works](#2--how-it-works)  
> - Add or remove elements
> - Change for duplicate or copy
> - Mix tranforms
#### [3 - Translation](#3--translation)
#### [4 - Scaling](#4--scaling)
#### [5 - Rotation](#5--rotation)
> - Add pivot
#### [6 - Options](#6--options)
##### [6.1 Rows](##6.1--rows)
> - Variation
##### [6.2 Random](##6.2--random)
#### [7 - Examples](#7--examples)
#### [8 - Troubleshoots](#8--troobleshoots)

---
# Introduction
## What's array tools ?
Array tools is an addon for Blender 2.80+ to create array with random options. Mix translation, scale and rotation array in any direction.

## Why using this addon, Blender has already an array modifier ?
True but for rotation array, the modifier isn't handy. Have you ever tried to create a spiral stairs?
Plus, there's no way for scale.

---
# 1- Installation
(remove any previous version)
* download the files (download zip)
* in Blender, go to edit > user preferences > add-ons > install... and select the zip file
* check the array_tools tab

---
# 2- How it works
* In object mode, select the reference object for array.
* In the sidebar, look for ArrayTools tab

The addon looks like the image below at the beginning.

![](images/array_start.jpg)

_Note : the tab will show only in object mode and with an object selected._

* click on the start button

From here, users have many options.

![](images/array_parts.jpg)
**Warning : please do not use undo when playing with settings.**

## Add or remove elements ![](images/array_tools-count.jpg)

Increase (or decrease if count is upper than two : original + copy) number of objects.

>If you need 10 copies, click the right arrow or click and type 11 in the count. As you notice, the reference count as one element.

Note : the location of a new object depends on the last mode used (offset or global).

## Change for duplicate or copy ![](images/array_tools-copy.jpg)

By default, a copy is a duplicate or copy link. Check this if you want only copy(ies) of your object.

## Mix tranforms
At any time, the value of all transforms may be changed.

---
# 3- Translation
## Change the translation offset or global distance between objects
Translation is the transform by default. Choose between offset or global according to your needs.

Offset is the distance between each element. While global is the distance between the reference and the last element.
Each time one of them is modified, the other is updated.

![](images/array_tools-tr.jpg)

>Examples:  
>At the beginning, the count is at 2 : the reference and one copy which mean, offset and global are the same distance.
>
>In another example, let's change x offset to 3 meters and add one element (so count = 3). The new copy is therefore at 3 meters on x axis from the first copy. Global updates to 6 meter on x axis.
>
>One more example, change the x global to 10 meters and add another element (count is at 4). The last element created is at 10 meters from the reference. And offset is updated.

_Note : global distance can be useful for stairs when you know the length and the height._

---
# 4- Scaling
## Change the scale offset or global  
Like translation, you have the choice between offset or global scale.
![](images/array_tools-sc.jpg)

Offset is the scale of the first copy, and global of the last copy.
Default scale is 100 %, unlike Blender which is 1.
Below 100 % the object will be smaller and bigger above.

>Which mean if the x offset scale is at 80 % and with 3 copies. (count at 4 don’t forget), on x offset, the first copy will be at 80 %, the second at 60 % and the last at 40 %. Since the last is at 40 %, global x offset will be also at 40 %.


_Notice that with many copy the scale may be negative._

---
# 5- Rotation
## Change the rotation offset or global
In rotation, offset is the angle formed by the origin of the reference object, the pivot and the origin of the first copy.

![](images/array_tools-rot.jpg)

While global is the angle formed by the origin of the reference object, the pivot and the last copy.

Use one of the three buttons for a quick 360°.

## Add pivot
![](images/array_tools-pivot.jpg)

User may choose a pivot. If none, origin of the reference is used instead (avoid the array copy).

---
# 6- Options
Options contains rows and random.
## 6.1- Rows
Rows options looks like this.

![](images/array_rows.jpg)

Count is the same as the one at the top of the addon and gives the number of objects in _column_ and row indicates the number of elements in _row_.

Translation, scale and rotation can be mix like others transforms but these one affect only the rows.

At the bottom, a total and the number of elements of the current row are displayed.

### Variation
![](images/array_variation.jpg)

Variation is a special part of the rows options since it gives you the ability to vary the number of elements in a row between -5 to +5 elements.

An illustration is always preferable to a long explanation so here an example of a variation of -1.

![](images/array_variation_left.jpg)

_Note : be careful when using the variation as the number of elements increase greatly._

Since the rows haven’t the same size, you can change their aligment : left, centrer and right.

Here the same example but with center align.

![](images/array_variation_center.jpg)

And with right align.

![](images/array_variation_right.jpg)

## 6.2- Random
### Add random
Two modes are available in random.

- a simple mode for all axis.

![](images/array_random_simp.jpg)

Check the box(es) to add translation, scale and / or rotation and change the values. Then, modify the seed.

- an advance mode for precision.

![](images/array_random_adv.jpg)

Use the fill buttons to get random values. Don't forget to check transforms to be include in random.

## At the end
When all settings are ready, click on the "done!" button or cancel your choices with the "cancel" button.


Have fun !

---
# 7- Examples
As a conclusion here are some examples of what you could create. (all examples are made with the default scene)

![](images/array_example1.jpg)
![](images/array_example2.jpg)
![](images/array_example3.jpg)
![](images/array_example4.jpg)
![](images/array_example5.jpg)
![](images/array_example6.jpg)
![](images/array_example7.jpg)

---
# 8- Troobleshoots
#### The tab has disapeared, what can I do ?
Simply click on any object in the scene. The name of reference object is store when you click on the start button. So no worry, continue to play with the addon.

#### I find a mistake, where can I report it ?
You can report [here](http://github.com/Elreenys/array_tools/issues) or leave a comment at [blenderartists.](https://blenderartists.org/t/array-tools-all-in-one-for-translation-scale-and-rotation-array/1170295/70)
