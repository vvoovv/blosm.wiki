[![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/blender-osm.png)](https://gumroad.com/l/blender-osm)

## Contents
* [Introduction](#introduction)
* [Installation](#installation)
* [OpenStreetMap import from the server](#openstreetmap-import-from-the-server)
* [OpenStreetMap Import from a local file](#openstreetmap-import-from-a-local-file)
* [Terrain import](#terrain-import)
* [Import Settings](#import-settings)
* [Roads and Paths](#roads-and-paths)
* [Tips and Tricks](#tips-and-tricks)
  * [Custom map projections](#custom-map-projections)
* [Limitations](#limitations)
* [Links and Contacts](#links-and-contacts)

## Introduction

**blender-osm** is an addon for Blender. It provides one click download and import of OpenStreetMap and terrain data with global coverage.

[Get the addon for just $5.90!](https://gumroad.com/l/blender-osm)

By [buying](https://gumroad.com/l/blender-osm) the addon you support the addon development. All customers will get the addon source code under GPL license!

The following items can be imported by the addon:
* **Buildings**. Building height and number of floors are used to create the final scene. Composition into 3D parts for a building with the complex structure is also processed. A large number of roof shapes is supported: [[flat|Supported-Roof-Shapes#flat]], [[gabled|Supported-Roof-Shapes#gabled]], [[hipped|Supported-Roof-Shapes#hipped]] (for a quadrangle outline only), [[mono-pitched|Supported-Roof-Shapes#mono-pitched]], [[half-hipped|Supported-Roof-Shapes#half-hipped]], [[round|Supported-Roof-Shapes#round]], [[pyramidal|Supported-Roof-Shapes#pyramidal]], [[gambrel|Supported-Roof-Shapes#gambrel]], [[dome|Supported-Roof-Shapes#dome]], [[onion|Supported-Roof-Shapes#onion]] and [[saltbox|Supported-Roof-Shapes#saltbox]]. If a terrain is provided, buildings are placed on the terrain automatically.
* **Water objects** (rivers and lakes). Imported as polygons. Coastlines for seas and oceans are importes as edges. If a terrain is provided, polygons for water objects are projected on the terrain.
* **Vegetation areas** (forests, grass, scrubs). Imported as polygons. If a terrain is provided, polygons for vegetation areas are projected on the terrain.
* Imported **roads, paths and railways** have width. They are represented by Blender curves with a profile object.
* **Terrain**. _blender-osm_ downloads and imports real world terrain data with global coverage and the resolution about 30 meter. [[More information|Terrain]].

Polygons with holes are supported!

## Installation
The addon requires at least Blender 2.76, but it makes sense to use the latest version of Blender.

[Buy](https://gumroad.com/l/blender-osm) the addon for just $5.90. You will get a zip archive with the name _blender-osm.zip_. Do not unpack it! If you are on Mac and it unpacked the file automatically, compress the folder back to _blender-osm.zip_.

Install the addon via the usual Blender way:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/installation.png)
* Delete the previous version of the addon if you have one:
    * _File → User Preferences... → Addons_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/a.png)
    * Type _osm_ in the search box ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/b.png) in the top left corner of the _Addons_ tab to find the addon
    * Press _Remove_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/c.png) button in the GUI box with the header _Import-Export: Import OpenStreetMap (.osm)_
* _File → User Preferences... → Addons ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/a.png) → Install from File..._ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/d.png)
* Find the file _blender-osm.zip_ in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable an addon_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/e.png)
* Set a directory to store downloaded OpenStreetMap and terrain files by pressing the button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/f.png). It makes sense to create a special directory for that. It's strongly recommended to uncheck the option _Relative Path_ in the file dialog when setting that directory as shown [here](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/relative_path.png).
* Press _Save User Settings_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/g.png) in the _Blender User Preferences_ window
* Perform a quick test of **blender-osm**. The addon GUI is located on the `osm` tab ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/h.png) of the left side panel of the Blender _3D View_ (see the [image](#openstreetmap-import-from-the-server) below). The panel is also known as _Tool shelf_ and toggled with the `T` key. Simply press the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/i.png). In a few seconds the Moscow Kremlin should appear in Blender. It is a good example of well mapped area in 3D.


## OpenStreetMap import from the server
![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_osm_from_server.png)

* Press the button _select_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/j.png) to select a map extent for your area of interest. A browser window pops up with the special page to select the map extent. Follow the instructions on the webpage. At the end of this step you will have a string with coordinates copied to the clipboard. Now return back to Blender.
* Press the button _paste_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/k.png) to paste the coordinates of your area of interest.
* If you want to place OpenStreetMap buildings and other objects on the terrain, download and import the terrain first by setting the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/l.png) to _terrain_. Further details about terrain download and import can be found [here](#terrain-import). At the end of terrain import a Blender object for the terrain will be set automatically in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/m.png). You can also set a Blender object for the terrain imported before. Actually an arbitrary Blender MESH object can be set as a terrain in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/m.png). Leave that field blank to place all imported OpenStreetMap objects on the zero level.
* **blender-osm** comes with reasonable default settings. However you might want to tweak some of them as described in [Import Settings](#import-settings)
* Optional: toggle Blender System Console to track the progress of download and import of OpenStreetMap (_Window → Toggle System Console_).
* Press the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/i.png) to start download and import of OpenStreetMap data.
* The imported scene can be dozens of kilometers wide! It makes sence to set the far clipping distance of the 3D View at least to 10 thousand! The setting is located on the right side panel of the Blender _3D View_ (see the [image](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/far_clipping_distance.png)). The panel is also known as _Properties region_ and toggled with the `N` key. You may also want to increase the far clipping distance of your render cameras.
* Enjoy the imported scene!


## OpenStreetMap import from a local file
* Important! Do not forget to set a directory in the addon preferences to store downloaded OpenStreetMap and terrain files as described in the [installation instructions](#installation). The directory is set in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/f.png) on the [image](#installation) above.
* Set the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/n.png) to _file_ (see the [image](#openstreetmap-import-from-the-server) above).
* Select an OpenStreetMap file on your local disk by pressing the button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png) as shown on the image below:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_osm_from_file.png)

* The rest of the steps is the same as for the [OpenStreetMap import from the server](#openstreetmap-import-from-the-server). Note that the GUI for selecting a map extent is not shown since the map extent is defined by your OpenStreetMap file.


## Terrain import
* Set the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/l.png) to _terrain_ (see the [image](#openstreetmap-import-from-the-server) above).

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_terrain.png)
* Select a map extent for your area of interest as described at the beginning of [OpenStreetMap import from the server](#openstreetmap-import-from-the-server). If the map extent was set before, you can skip this step.
* Optional: toggle Blender System Console to track the progress of download and import of the terrain (_Window → Toggle System Console_).
* Press the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/i.png) to start download and import of the terrain.
* The imported terrain can be dozens of kilometers wide! It makes sence to set the far clipping distance of the 3D View at least to 10 thousand! The setting is located on the right side panel of the Blender _3D View_ (see the [image](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/far_clipping_distance.png)). The panel is also known as _Properties region_ and toggled with the `N` key. You may also want to increase the far clipping distance of your render cameras.
* You may want to edit the mesh of the imported terrain in the Blender _EDIT_ or _SCULPT_ modes. In the _EDIT_ mode you may find useful [proportional editing](https://docs.blender.org/manual/en/dev/editors/3dview/object/editing/transform/control/proportional_edit.html#edit-mode).
* Now you can set the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/l.png) to _OpenStreetMap_ and import OpenStreetMap from the [server](#openstreetmap-import-from-the-server) or from a [local file](#openstreetmap-import-from-a-local-file).


## Import Settings
The addon comes with reasonable default settings. However you might want to tweak some of them.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/settings.png)

**Import from**<br>
The setting defines if OpenStreetMap data will be imported from the [server](#openstreetmap-import-from-the-server) or from a [local file](#openstreetmap-import-from-a-local-file).
***

**Terrain**<br>
Set a Blender object serving as a terrain to place OpenStreetMap buildings and other objects on the terrain. **blender-osm** can download and import terrain data with global coverage and the resolution about 30 meter ([more information](#terrain-import)). An arbitrary Blender MESH object can serve as a terrain. Leave the field blank to place all imported OpenStreetMap objects on the zero level.
***

The next setting sets the mode of operation: either _3D_ or _2D_. In the _2D_ mode buildings are imported as flat polygons.
***

The next group of settings defines which items will be imported.

**Import buildings**<br>
If checked import buildings. The addon follows OSM [Simple 3D buildings](https://wiki.openstreetmap.org/wiki/Simple_3D_buildings) specification in the _3D_ mode. If a Blender object for the terrain is set, buildings will be placed on the terrain.

The settings _Import water objects_, _Import forests_, _Import other vegetation_, _Import roads and paths_, _Import railways_ share some common properties. The related OpenStreetMap objects are imported as flat polygons or edges. If a Blender object for the terrain is set, polygons and edges for the OSM objects are cut by means of the BOOLEAN modifier to be within the limits of the terrain. A special Blender object with the suffix __envelope_ in its name (e.g. _Terrain_envelope_) is created. The object serves as bounding envelope for the terrain. Also, if a Blender object for the terrain is set, polygons and edges for the OSM objects are projected on the terrain by means of the Blender SHRINKWRAP modifier. You may want to increase the parameter _Offset_ of the SHRINKWRAP modifier to prevent hiding of OSM polygons and edges by the terrain mesh. By default polygons and edges for the OSM objects are also sliced along the global axes _X_ and _Y_ to project them on the terrain correctly. See also the description of the settings _Slice flat layers_ and _Slice size_ below.

**Import water objects**<br>
If checked import water objects (rivers and lakes) as polygons and coastlines for seas and oceans as edges. You will need to create one or more faces manually for the seas and oceans limited by the edges representing those coastlines. Obviously you can skip this step, if your OpenStreetMap data do not contain any coastline.

**Import forests**<br>
If checked import forests and woods as polygons.

**Import other vegetation**<br>
If checked import other vegetation (grass, meadow, scrub) as polygons.

**Import roads and paths**<br>
If checked import roads and paths as Blender curves with a profile object. Please refer to the section [Roads and Paths](#roads-and-paths) how to edit the width of a specific road type.

**Import railways**<br>
If checked import railways as Blender curves with a profile object. Please refer to the section [Roads and Paths](#roads-and-paths) how to edit the railway width.

***

**Default roof shape**<br>
The setting defines a roof shape to use if the roof shape is not set in the OSM file. The default roof shape is _flat_. It makes sense to set the default roof shape to _gabled_ for a village, which is a reasonable assumption for many villages in the world. 

**Level height**<br>
The setting defines the average level height in meters. It is used by the addon if the building height is defined by the number of levels (i.e. not by the total height in meters). The addon randomizes the level height around the given average level height.

**Default number of levels**<br>
The default number of levels is assigned to an imported building if the building height (either in meters or in the number of levels) is not set for the building in the OSM file. To achieve realism you can add several default numbers of levels with their relative weights between 1 and 100. Use the buttons `+` and `-` to add or delete an entry for the default number of levels. On the [screenshot](#import-settings) above the default number of levels _5_ has the relative weight _40_, while the default number of levels _4_ has the relative weight _10_. It means that a building will get _5_ levels 4 times more often than _4_ levels.

**Straight angle threshold**<br>
The setting is responsible for eliminating straight angles in imported building outlines. The straight angle is formed by an excessive point in the building outline due to the nature of the OpenStreetMap project. By default the ridge of a gabled roof is assumed to be parallel to the longest side of the building outline. So it is important to eliminate straight angles in a building outline to get the correct direction of the roof ridge. The setting defines the minimum angle between the edges of a building outline to remove the point between the edges from the outline. Note that a small straight angle threshold may lead to the removal of all points of a round building outline.

***
**Import as a single object**<br>
**Arrange into layers**

These two settings influence the import result together.

Layers (further referred to as _addon layers_) meant in the setting _Arrange into layers_ are not to be confused with Blender layers! The addon layers are defined by the settings mentioned above: buildings, roads and paths, railways, water, forests, vegetation.

&#9745; _Import as a single object_ checked<br>
&#9745; _Arrange into layers_ checked

This is the default state of the settings.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_03.png)

OSM elements belonging to a specific addon layer are imported as the single Blender object, so a separate Blender object is created only for each addon layer (not for each OSM element).

_________________________________________________<br>
&#9744; _Import as a single object_ unchecked<br>
&#9745; _Arrange into layers_ checked

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_04.png)

An OSM element is imported as a separate Blender object and parented to a Blender EMPTY object representing the related _addon layer_. A complex building composed of several parts is imported as a single Blender object in the _3D_ mode. Only the building outline is imported for that complex building in the _2D_ mode.

All OSM tags of each imported OSM element are set as Blender custom properties for the related Blender object:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_05.png)

If a Blender object for the terrain is set, the setting _Import as a single object_ is assumed to be checked for the flat addon layers (water, forests, vegetation, roads, railways), but the actual value of that setting is still taken into account for buildings.

_________________________________________________<br>
&#9745; _Import as a single object_ checked<br>
&#9744; _Arrange into layers_ unchecked

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_06.png)

All OSM elements are imported as the single Blender object.

If a Blender object for the terrain is set, the setting _Arrange into layers_ is assumed to be checked for the flat addon layers (water, forests, vegetation, roads, railways), but the actual value of that setting is still taken into account for buildings.

_________________________________________________<br>
&#9744; _Import as a single object_ unchecked<br>
&#9744; _Arrange into layers_ unchecked

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_07.png)

An OSM element is imported as a separate Blender object. All created Blender objects are parented to the same Blender EMPTY object. A complex building composed of several parts is imported as a single Blender object in the _3D_ mode. Only the building outline is imported for that complex building in the _2D_ mode. All OSM tags of each imported OSM element are set as Blender custom properties for the related Blender object.

If a Blender object for the terrain is set, both settins are assumed to be checked for the flat addon layers (water, forests, vegetation, roads, railways), but the actual values of the settings are still taken into account for buildings.

***

**Ignore existing georeferencing**<br>
If checked, existing georeferencing for the Blender scene is ignored. A Blender scene is called georeferenced if it has custom properties _lat_ and _lon_. The geographical coordinates _lat_ and _lon_ correspond to the the origin of the Blender global coordinate system. OpenStreetMap and terrain data are imported with respect to those geographical latitude and longitude if the setting is unchecked. **blender-osm** sets custom properties _lat_ and _lon_ for the Blender scene if the scene does not have them or if the setting is checked.

***
**Slice flat layers**<br>
**Slice size**<br>
The settings are available only if a Blender object for the terrain is set. If the setting _Slice flat layers_ is checked, the flat addon layers (water, forests, vegetation, roads, railways) are sliced along the global axes _X_ and _Y_ to project them on the terrain correctly. The setting _Slice size_ defines the slice size along both axes _X_ and _Y_.


## Roads and Paths
Roads and paths are imported as Blender curves with a profile object.

The profile objects for the roads and paths are located in the second Blender layer. A specific profile object is set for each type of a road or path. The width of the specific road type can be adjusted by editing the related profile object in the following way:
* Select the Blender curve representing the desired road type.
* Go to the curve settings in the properties window to see the name of the Blender object for the curve profile. It's set in the GUI field _Bevel Object_:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/bevel_object_for_roads.png)

* Press `Shift 2` to see both the imported OpenStreetMap scene and the roads profiles. The latter are located in the close vicinity of the origin of the Blender coordinate system.
* Select the related road profile and press `Tab` to start editing it the _EDIT_ mode.
* Perform scaling of the profle vertices or simply move them. The corresponding road or path will change interactively as you edit its profile.
* Press `Tab` again to finish editing the road profile.

To convert Blender curves to mesh, select the desired curves press `Alt C` and select _Mesh from Curve/Meta/Surf/Text_ in the popup menu.


## Tips and Tricks
Set far clipping distance of the 3D View and your render cameras at least to 10 thousand! The imported scene can be dozens of kilometers wide!
***
Take care with large _.osm_ files (hundreds of megabytes and more)! For example, an OSM file used to create the scene of New York center shown on the very top image had the size of 350 Mb. It contained more than 100.000 buildings. It took about 1 hour to import the file. Even larger _.osm_ files may hang up your computer completely.
***
Color and physical material for the walls and the roof aren't set for each building in an OSM file. If they are missing, the addon applies the default Blender materials for the walls and the roof. Those default Blender materials have the names _wall_ and _roof_ respectively.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_02.png)

You can edit the Blender materials _wall_ and _roof_ or replace them with your own.

### Custom map projections
To use a custom map projection defined by a SRID (e.g. _EPSG:3857_) or by PROJ.4 parameters (e.g. _+proj=tmerc +a=6378137 +b=6378137 +lat_0=55.752 +lon_0=37.618 +k_0=1 +x_0=0 +y_0=0 +units=m_) install and activate the [bpyproj](https://github.com/JeremyBYU/bpyproj/releases/download/v1.0.0/bpyproj.zip) addon. Extra GUI fields will appear at the bottom part of the _blender-osm_ GUI panel. To return the default _blender-osm_ projection simply deactivate the _bpyproj_ addon. See the _bpyproj_ [documentation](https://github.com/JeremyBYU/bpyproj/blob/master/README.md) for additional details.

## Limitations
* Hipped roofs are supported only for a quadrangle building outline
* Only simple diffuse materials are applied to the imported objects at the moment.

## Links and Contacts
* [**blender-osm** addon](https://gumroad.com/l/blender-osm)
* e-mail: [prokitektura+support@gmail.com](mailto:prokitektura+support@gmail.com)
* facebook: [prokitektura](https://www.facebook.com/prokitektura)
* twitter: [@prokitektura](https://twitter.com/prokitektura)
* blenderartists.org: [thread](https://blenderartists.org/forum/showthread.php?334508-Addon-blender-osm-OpenStreetMap-and-terrain-for-Blender)
<br>post questions, nice renderings created with the addon and your experience with the addon
* bugs and feature requests: [issues](https://github.com/vvoovv/blender-osm/issues)

