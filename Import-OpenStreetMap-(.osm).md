## Introduction
The plugin imports all objects with the tag _building_ from a file in the OpenStreetMap format (.osm). OSM objects can be imported as flat objects or as extruded objects with the specified thickness. Imported OSM data can be used to georeference a 3D model, i.e. to assign the model geographical coordinates and rotation angle.

The [transverse Mercator projection](http://en.wikipedia.org/wiki/Transverse_Mercator_projection) with the central meridian coming through the center of the imported area is used for the import. The projection choice is explained by the negligible size distortion in the vicinity of the central meridian.

## Installation
Download the latest version of the plugin [io_import_scene_osm.py](https://raw.githubusercontent.com/vvoovv/blender-geo/master/io_import_scene_osm.py) and intall via the usual Blender way:
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _"Install from File..."_ button
* Enable the plugin by checking the _"Enable an addon"_

## Preparation
Prepare a file in the OpenStreetMap format (.osm) limiting its extent to a small area of interest. You can use the [JOSM](https://josm.openstreetmap.de) program to download OSM data, edit and save it to the .osm file.

It's recommended to import OSM data to a Blender layer different from the layer where the model itself is located. Make the layer for the OSM data the only visible layer, by pressing the key with the layer number.

## Usage
* _File → Import → OpenStreetMap (.osm) → Install from File..._
* Find the file in your file system
* Optionally set a non-zero thickness to get extruded objects instead of flat ones
* Press _"Import OpenStreetMap"_ button

