## Introduction

The plugin creates one-vertex mesh object at the current 3D cursor location. This can be useful when Blender's background image is used as a guide image to create a 3D object.

## Installation
Download the latest version of the plugin [vertex_object_at_cursor.py](https://raw.githubusercontent.com/vvoovv/blender-geo/master/vertex_object_at_cursor.py) and install it via the usual Blender way:
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the plugin by checking the _Enable an addon_

## Usage
* Place the 3D cursor at the desired location in the Blender _Object mode_
* Press the _One-vertex object at the cursor_ button at the _New Object_ panel on the _Tool_ shelf:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/vertex_object_at_cursor_01.png)

A new object is created at the current 3D cursor location. The object constists of only one vertex. The Blender _Edit mode_ is set, so you can immediately start editing the new object.