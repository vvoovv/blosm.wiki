## Introduction
The plugin imports all objects with the tag _building_ from a file in the OpenStreetMap format (_.osm_). OSM objects can be imported as flat Blender objects or as extruded ones with the specified thickness. Imported OSM data can be used to georeference a 3D model, i.e. to assign the model geographical coordinates and rotation angle.

The [transverse Mercator projection](http://en.wikipedia.org/wiki/Transverse_Mercator_projection) with the central meridian coming through the center of the imported area is used for the import. The projection choice is explained by the negligible size distortion in the vicinity of the central meridian.

## Installation
Download the latest version of the plugin [io_import_scene_osm.py](https://raw.githubusercontent.com/vvoovv/blender-geo/master/io_import_scene_osm.py) and install it via the usual Blender way:
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the plugin by checking the _Enable an addon_

## Preparation
Prepare a file in the OpenStreetMap format (.osm) limiting its extent to a small area of interest. You can use the [JOSM](https://josm.openstreetmap.de) editor to download OSM data, edit and save it to the _.osm_ file.

It's recommended to import OSM data to a Blender layer different from the layer where the model itself is located. Make the layer for the OSM data the only visible layer, by pressing the key with the layer number.

## Usage
* _File → Import → OpenStreetMap (.osm)_
* Find the file in your file system
* Optionally set a non-zero thickness to get extruded objects instead of flat ones
* Press _Import OpenStreetMap_ button

## Details
The center of the import OSM area will be located at the origin of the Blender global coordinate system.

All imported OSM objects will be parented to an empty Blender object with the same name as the imported OSM file (_map.osm_ on the image below):

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/import_osm_01.png)

The name of each imported OSM building is composed in the following way
* tag _name_ if provided (_The Church of Our Lady_ on the image above), otherwise
* tags _addr:housenumber_ and _addr:housenumber_ if provided (_South street, 5_ on the image above)

All OSM tags of each imported OSM object are set as Blender _Custom Properties_ for the object in question:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/import_osm_02.png)

The empty Blender object used as the parent for the imported OSM objects, is assigned 2 custom Blender properties: _latitude_ and _longitude_. They correspond to the center of the imported OSM area.

Objects from a subsequent OSM file import will be parented to a separate empty Blender object with the corresponding OSM file name.

The plugin checks before each import if there is an empty Blender object with custom properties _latitude_ and _longitude_. If that empty object is found, its _latitude_ and _longitude_ will be used as the center for the import. In other words, the newly imported OSM objects will be placed correctly with respect to previously imported OSM objects.

To delete all OSM objects from a specific import:
* find and select their parent object in the _Outliner_,
* from the context menu choose _Select Hierarchy_,
* delete the selected objects via usual Blender way by pressing _X_ key.