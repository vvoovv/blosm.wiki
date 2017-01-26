[![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm.png)](https://gumroad.com/l/blender-osm)

## Contents
* [Introduction](#introduction)
* [OpenStreetMap files](#openstreetmap-files)
* [Installation](#installation)
* [Usage](#usage)
* [Import Settings](#import-settings)
* [Tips and Tricks](#tips-and-tricks)
* [Limitations](#limitations)
* [Links](#links)

## Introduction

The addon imports a file in the OpenStreetMap format (.osm).

[Get the addon for just $3.85!](https://gumroad.com/l/blender-osm)

By [buying](https://gumroad.com/l/blender-osm) the addon you support the addon development. All customers will get the addon source code under GPL license!

The following items can be imported by the addon:
* **Buildings**. Building height, number of floors are used to create the final scene. Composition into 3D parts for a building with the complex structure is also processed. A large number of roof shapes is supported: [flat](https://github.com/vvoovv/blender-osm/wiki/Supported-Roof-Shapes#flat), [gabled](https://github.com/vvoovv/blender-osm/wiki/Supported-Roof-Shapes#gabled), [hipped](https://github.com/vvoovv/blender-osm/wiki/Supported-Roof-Shapes#hipped) (for a quadrangle outline only), [mono-pitched](https://github.com/vvoovv/blender-osm/wiki/Supported-Roof-Shapes#mono-pitched), [half-hipped](https://github.com/vvoovv/blender-osm/wiki/Supported-Roof-Shapes#half-hipped), [round](https://github.com/vvoovv/blender-osm/wiki/Supported-Roof-Shapes#round), [pyramidal](https://github.com/vvoovv/blender-osm/wiki/Supported-Roof-Shapes#pyramidal), [gambrel](https://github.com/vvoovv/blender-osm/wiki/Supported-Roof-Shapes#gambrel), [dome](https://github.com/vvoovv/blender-osm/wiki/Supported-Roof-Shapes#dome), [onion](https://github.com/vvoovv/blender-osm/wiki/Supported-Roof-Shapes#onion) and [saltbox](https://github.com/vvoovv/blender-osm/wiki/Supported-Roof-Shapes#saltbox).
* **Water objects** (rivers and lakes). Imported as polygons. Coastlines for seas and oceans are importes as edges.
* **Vegetation areas** (forests, grass, scrubs). Imported as polygons.
* Highways, paths and railways. Imported as edges.

Polygons with holes are supported!

## Installation
The addon requires at least Blender 2.76, but it makes sense to use the latest version of Blender.

[Buy](https://gumroad.com/l/blender-osm) the addon for just $3.85. You will get a zip archive. Do not unpack it! Install it via the usual Blender way:
* Delete the previous version of the addon if you have one:
    * _File → User Preferences... → Addons_
    * Type _osm_ in the search box in the top left corner of the _Addons_ tab to find the addon
    * Press _Remove_ button in the GUI box with the header _Import-Export: Import OpenStreetMap (.osm)_
* _File → User Preferences... → Addons → Install from File..._
* Find the zip archive in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable an addon_
* Press _Save User Settings_ in the _Blender User Preferences_ window

## OpenStreetMap files
Small OSM files (several megabytes) for an area of interest can be downloaded from the main OSM [website](https://www.openstreetmap.org/export). Press _Manually select a different area_ to select the area of interest interactively or enter its coordinates in the input fields. The same [webpage](https://www.openstreetmap.org/export) lists additional services to download larger extracts from the OSM database.

## Usage
* _File → Import → OpenStreetMap (.osm)_
* Find an OpenStreetMap file in your file system
* Press _Import OpenStreetMap_ button
* Enjoy the imported scene!


## Import Settings
The addon comes with reasonable default settings. However you might want to tweak some of them. The panel with the import settings is located on the left side of the dialog window for choosing an OSM file.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_01.png)

The first setting sets the mode of operation: either _3D_ or _2D_. In the _2D_ mode buildings are imported as flat polygons.
***
The next group of settings defines which items will be imported.

**Import buildings**<br>
If checked import buildings. The addon follows OSM [Simple 3D buildings](https://wiki.openstreetmap.org/wiki/Simple_3D_buildings) specification in the _3D_ mode.

**Import water objects**<br>
If checked import water objects (rivers and lakes) as polygons and coastlines for seas and oceans as edges. You will need to create one or more faces manually for the seas and oceans limited by the edges representing those coastlines. Obviously you can skip this step, if your OSM file doesn't contain any coastline. Besides coastlines the other water objects (rivers and lakes) are also imported as edges, if they were mapped as OpenStreetMap [multipolygon relations](http://wiki.openstreetmap.org/wiki/Relation:multipolygon) and lie partially beyond the bounds of the OSM file. In that case create faces manually for the related water objects as well.

**Import forests**<br>
If checked import forests and woods as polygons.

**Import other vegetation**<br>
If checked import other vegetation (grass, meadow, scrub) as polygons

**Import roads and paths**<br>
If checked import roads and paths as edges.

**Import railways**<br>
If checked import railways as edges.

***

**Default roof shape**<br>
The setting defines a roof shape to use if the roof shape wasn't set in the OSM file. The default roof shape is _flat_. It makes sense to set the default roof shape to _gabled_ for a village, which is a reasonable assumption for many villages in the world. 

**Default building height**<br>
The setting defines the default building height in meters. It is assigned to an imported building if the building height (either in meters or in the number of levels) wasn't set for the building in the OSM file.

**Level height**<br>
The setting defines the level height in meters. It is used by the addon if the building height is defined by the number of levels (i.e. not by the total height in meters).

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

_________________________________________________<br>
&#9745; _Import as a single object_ checked<br>
&#9744; _Arrange into layers_ unchecked

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_06.png)

All OSM elements are imported as the single Blender object.

_________________________________________________<br>
&#9744; _Import as a single object_ unchecked<br>
&#9744; _Arrange into layers_ unchecked

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_07.png)

An OSM element is imported as a separate Blender object. All created Blender objects are parented to the same Blender EMPTY object. A complex building composed of several parts is imported as a single Blender object in the _3D_ mode. Only the building outline is imported for that complex building in the _2D_ mode. All OSM tags of each imported OSM element are set as Blender custom properties for the related Blender object.

## Tips and Tricks
Set far clipping distance of the 3D View and your render cameras at least to 10 thousand! The imported scene can be dozens of kilometers wide!
***
Take care with large _.osm_ files (hundreds of megabytes and more)! For example, an OSM file used to create the scene of New York center shown on the very top image had the size of 350 Mb. It contained more than 100.000 buildings. It took around 1 hour to import the file. Even larger _.osm_ files may hang up your computer completely.
***
Color and physical material for the walls and the roof aren't set for each building in an OSM file. If they are missing, the addon applies the default Blender materials for the walls and the roof. Those default Blender materials have the names _wall_ and _roof_ respectively.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_02.png)

You can edit the Blender materials _wall_ and _roof_ or replace them with your own.

## Limitations
* Hipped roofs are supported only for a quadrangle building outline
* Only simple diffuse materials are applied to the imported objects at the moment.

## Links
* [Addon](https://gumroad.com/l/blender-osm)
* e-mail: [prokitektura+support@gmail.com](mailto:prokitektura+support@gmail.com)
* facebook: [prokitektura](https://www.facebook.com/prokitektura)
* twitter: [@prokitektura](https://twitter.com/prokitektura)
* blenderartists.org: [thread](http://blenderartists.org/forum/showthread.php?334508-Addon-Import-OpenStreetMap-(-osm))
<br>post questions, nice renderings created with the addon and your experience with the addon
* bugs and feature requests: [issues](https://github.com/vvoovv/blender-osm/issues)
