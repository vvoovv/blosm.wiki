## Introduction
The  addon imports building outlines, roads and paths from a file in the OpenStreetMap format (_.osm_). OSM objects can be imported as flat Blender objects or as extruded ones with the specified thickness. Either new custom properties _latitude_ and _longitude_ are set for the active Blender scene or previous values of the custom properties _latitude_ and _longitude_ are kept. In either case the Blender scene is said to be [[georeferenced | Georeferenced-Blender-Scene]].

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/import_osm.png)

## Installation
Download the latest version of the addon [io_import_scene_osm.py](https://raw.githubusercontent.com/vvoovv/blender-geo/master/io_import_scene_osm.py) and install it via the usual Blender way:
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable an addon_


## Donations
If you find the addon useful, please consider making a donation:

[![Please donate](https://www.paypalobjects.com/en_US/GB/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=NNQBWQ6TH2N7N)


## Preparation
Prepare a file in the OpenStreetMap format (.osm) limiting its extent to a small area of interest. You can use the [JOSM](https://josm.openstreetmap.de) editor to download OSM data, edit and save it to the _.osm_ file.

It's recommended to import OSM data to a Blender layer different from the layer where the model itself is located. Make the layer for the OSM data the only visible layer, by pressing the key with the layer number.


## Usage
* _File → Import → OpenStreetMap (.osm)_
* Find the file in your file system
* If _Ignore existing georeferencing_ checkbox is checked, existing [[georeferencing | Georeferenced-Blender-Scene]] is ignored and a new one is maked
* If _Import as a single mesh_ checkbox is checked, OSM objects are imported as a single mesh instead of separate Blender objects. This option makes sense if you are going to import a file with thousands of OSM buildings
* Check the _Import buildings_ checkbox to import building outlines
* Check the _Import roads and paths_ checkbox to import roads and paths as edges
* Optionally set a non-zero thickness to get extruded objects instead of flat ones
* Press _Import OpenStreetMap_ button

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/import_osm_03.png)


## Details

The [transverse Mercator projection](http://en.wikipedia.org/wiki/Transverse_Mercator_projection) with the central meridian coming through the center of the imported area is used for the import. The projection choice is explained by the negligible size distortion in the vicinity of the central meridian.

All imported OSM objects will be parented to an empty Blender object with the same name as the imported OSM file (_map.osm_ on the image below):

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/import_osm_01.png)

The name of each imported OSM building is composed in the following way:
* tag _name_ if provided (_The Church of Our Lady_ on the image above), otherwise
* tags _addr:housenumber_ and _addr:housenumber_ if provided (_South street, 5_ on the image above)

Objects from a subsequent OSM file import will be parented to a separate empty Blender object with the corresponding OSM file name.

All OSM tags of each imported OSM object are set as Blender custom properties for the object in question:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/import_osm_02.png)

If the active scene does not have custom properties _latitude_ and _longitude_ or if _Ignore existing georeferencing_ checkbox is checked, custom properties _latitude_ and _longitude_ are set for the active scene. They correspond to the center of the imported OSM objects. OSM objects skipped from the import are also skipped from the calculation of that center.

If the active scene does have custom properties _latitude_ and _longitude_ and _Ignore existing georeferencing_ checkbox is unchecked, the custom properties _latitude_ and _longitude_ are used as the center for the import. In other words, the newly imported OSM objects will be placed correctly with respect to previously imported OSM objects.

To delete all OSM objects from a specific import:
* find and select their parent object in the _Outliner_,
* from the context menu choose _Select Hierarchy_,
* delete the selected objects via usual Blender way by pressing _X_ key.