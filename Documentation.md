The documentation for the [premium version](https://prochitecture.gumroad.com/l/blosm) is located on the separate [[page | Premium Version]]. The [premium version](https://prochitecture.gumroad.com/l/blosm) provides the features of the base version listed below and more!

[![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/blosm_main.png)](https://prochitecture.gumroad.com/l/blender-osm)

## Contents
* [Introduction](#introduction)
* [Video tutorial](#video-tutorial)
* [Installation](#installation)
* [Import of 3D Cities in 3D Tiles Format](#import-of-3d-cities-in-3d-tiles-format))
* [OpenStreetMap import from the server](#openstreetmap-import-from-the-server)
* [OpenStreetMap Import from a local file](#openstreetmap-import-from-a-local-file)
* [Terrain import](#terrain-import)
* [Image overlay import](#image-overlay-import)
  * [Custom URL](#custom-url)
  * [Export of terrain texture](#export-of-terrain-texture)
* [GPX import](#gpx-import)
* [Import Settings](#import-settings)
* [Roads and Paths](#roads-and-paths)
* [Tips and Tricks](#tips-and-tricks)
  * [Custom map projections](#custom-map-projections)
* [Limitations](#limitations)
* [Links and Contacts](#links-and-contacts)

## Introduction

**Blosm** is an addon for Blender, formerly known as Blender-OSM. It provides a few clicks import of Google 3D cities, OpenStreetMap and terrain data with global coverage.

[Get the addon here!](https://prochitecture.gumroad.com/l/blender-osm)

You might prefer to [pay](https://prochitecture.gumroad.com/l/blender-osm) some price for the addon to support its development. However it is completely optional. The addon source code is available under GPL license!

The following items can be imported by the addon:
* **Buildings**. Building height and number of floors are used to create the final scene. Composition into 3D parts for a building with the complex structure is also processed. A large number of roof shapes is supported: [[flat|Supported-Roof-Shapes#flat]], [[gabled|Supported-Roof-Shapes#gabled]], [[hipped|Supported-Roof-Shapes#hipped]] (for a quadrangle outline only), [[mono-pitched|Supported-Roof-Shapes#mono-pitched]], [[half-hipped|Supported-Roof-Shapes#half-hipped]], [[round|Supported-Roof-Shapes#round]], [[pyramidal|Supported-Roof-Shapes#pyramidal]], [[gambrel|Supported-Roof-Shapes#gambrel]], [[dome|Supported-Roof-Shapes#dome]], [[onion|Supported-Roof-Shapes#onion]] and [[saltbox|Supported-Roof-Shapes#saltbox]]. If a terrain is provided, buildings are placed on the terrain automatically.
* **Water objects** (rivers and lakes). Imported as polygons. Coastlines for seas and oceans are importes as edges. If a terrain is provided, polygons for water objects are projected on the terrain.
* **Vegetation areas** (forests, grass, scrubs). Imported as polygons. If a terrain is provided, polygons for vegetation areas are projected on the terrain.
* Imported **roads, paths and railways** have width. They are represented by Blender curves with a profile object.
* **Terrain**. _Blosm_ downloads and imports real world terrain data with global coverage and the resolution about 30 meter. [[More information|Terrain]].
* **GPX-tracks**. _Blosm_ can import GPX-tracks and project them on the terrain.

Polygons with holes are supported!

## Video tutorial
There is a video tutorial created by Nicko16: https://www.youtube.com/watch?v=Thx08Q4etVc. It was made for the [premium version](https://prochitecture.gumroad.com/l/blosm), however it's almost totally applicable for the base one.

## Installation
It is recommended to use the latest official stable version of Blender from https://www.blender.org/download/.

Get the addon [here](https://prochitecture.gumroad.com/l/blender-osm). You will get a zip archive with the name _blosm_2.7.5.zip_. Do not unpack it! If you are on Mac and it unpacked the file automatically, compress the folder back to _blosm.zip_.

Install the addon via the usual Blender way:

![](images/installation.png)
* Delete the previous version of the addon if you have one:
    * _Edit → Preferences... → Add-ons_ ![](images/letters/d.png)
    * Type _osm_ in the search box ![](images/letters/b.png) to find the addon
    * Press _Remove_ ![](images/letters/e.png) button_
* _File → User Preferences... → Add-ons ![](images/letters/d.png) → Install..._ ![](images/letters/a.png)
* Find the file _blosm_2.7.5.zip_ in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable Add-on_ ![](images/letters/c.png)
* Set a directory to store downloaded OpenStreetMap and terrain files by pressing the button ![](images/letters/f.png). It makes sense to create a special directory for that. It's strongly recommended to uncheck the option _Relative Path_ in the file dialog when setting that directory as shown [here](images/relative_path.png). Press the key `N` to toggle the panel with the option _Relative Path_ in the file dialog.
* Optional.

To use satellite imagery from ArcGIS location service, enter your ArcGIS access token in the field _ArcGIS access token_ ![](images/letters/h1.png). If you don't have it, press the button _Get it!_ ![](images/letters/h2.png) to get one for free. See the instruction [[Getting ArcGIS access token]] on how to get it.

To use satellite imagery and web maps provided by Mapbox company, enter your Mapbox access token in the field _Mapbox access token_ ![](images/letters/i1.png). If yout don't have it, press the button _Get it!_ ![](images/letters/i2.png) to get one for free. See the instruction [[Getting Mapbox access token]] on how to get it.

A Google 3D Tiles Key is required to import Google 3D cities. Enter your Google 3D Tiles Key in the field _Google 3D Tiles Key_ ![](images/letters/j1.png). If you don't have a Google 3D Tiles Key, press the button _Get it!_ ![](images/letters/j2.png) to get one. Note that a valid bank card number is needed to setup a billing account required to get the Google 3D Tiles Key. However your use of Google 3D Tiles in the Preview stage will be free of charge bound by the [usage limits](https://developers.google.com/maps/documentation/tile/usage_limits). Don't forget to enable the Maps Tiles API as described [here](https://developers.google.com/maps/documentation/tile/cloud-setup#enabling-apis). Also, you shouldn't apply any restrictions to your 3D Tiles Key.

* Perform a quick test of **Blosm**. The addon panel is located on the `Blosm` tab ![](images/letters/j.png) of the right side panel of the Blender _3D View_ (see the [image](#openstreetmap-import-from-the-server) below). The panel is toggled with the `N` key. Simply press the button _import_ ![](images/letters/m.png). In a few seconds the old town of Leipzig in Germany should appear in Blender.

## Basic usage
* [Import of Google 3D cities](#import-of-google-3d-cities)
* [OpenStreetMap import from the server](#openstreetmap-import-from-the-server)
* [OpenStreetMap Import from a local file](#openstreetmap-import-from-a-local-file)
* [Terrain import](#terrain-import)
* [Image overlay import](#image-overlay-import)
* [GPX import](#gpx-import)

## Import of 3D Cities in 3D Tiles Format
Blosm supports importing 3D city models in the open 3D Tiles format widely used for streaming large-scale 3D environments. Many cities are available in 3D Tiles format from Google, while some municipalities and regional authorities also publish their own open 3D Tiles datasets. A curated list of publicly available 3D Tiles datasets can be found [here](https://github.com/vvoovv/blosm/wiki/Data-sets-with-OGC-3D-Tiles).

For detailed instructions on importing 3D Tiles into Blender, refer to the following pages:
* [Import of Google 3D Tiles](https://github.com/vvoovv/blosm/wiki/Import-of-Google-3D-Cities)
* [Import of 3D Tiles from Other Providers](https://github.com/vvoovv/blosm/wiki/Import-of-3D-Tiles)

## OpenStreetMap import from the server
![](images/tool_shelf_osm_from_server.png)

* Press the button _select_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/g.png) to select a map extent for your area of interest. A browser window pops up with the special page to select the map extent. Follow the instructions on the webpage. At the end of this step you will have a string with coordinates copied to the clipboard. Now return back to Blender.
* Press the button _paste_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/h.png) to paste the coordinates of your area of interest.
* If you want to place OpenStreetMap buildings and other objects on the terrain, download and import the terrain first by setting the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/k.png) to _terrain_. Further details about terrain download and import can be found [here](#terrain-import). At the end of terrain import a Blender object for the terrain will be set automatically in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png). You can also set a Blender object for the terrain imported before. Actually an arbitrary Blender MESH object can be set as a terrain in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png). Leave that field blank to place all imported OpenStreetMap objects on the zero level.
* **Blosm** comes with reasonable default settings. However you might want to tweak some of them as described in [Import Settings](#import-settings)
* Optional: toggle Blender System Console to track the progress of download and import of OpenStreetMap (_Window → Toggle System Console_).
* Press the button _import_ ![](images/letters/m.png) to start download and import of OpenStreetMap data.
* The imported scene can be dozens of kilometers wide! It makes sence to set the far clipping distance of the 3D View at least to 10 thousand! The setting is located on the right side panel of the Blender _3D View_ (see the [image](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/far_clipping_distance.png)). The panel is toggled with the `N` key. You may also want to increase the far clipping distance of your render cameras.
* Enjoy the imported scene!


## OpenStreetMap import from a local file
* Important! Do not forget to set a directory in the addon preferences to store downloaded OpenStreetMap and terrain files as described in the [installation instructions](#installation). The directory is set in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/f.png) on the [image](#installation) above.
* Set the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/n.png) to _file_ (see the [image](#openstreetmap-import-from-the-server) above).
* Select an OpenStreetMap file on your local disk by pressing the button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/p.png) as shown on the image below:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_osm_from_file.png)

* The rest of the steps is the same as for the [OpenStreetMap import from the server](#openstreetmap-import-from-the-server). Note that the GUI for selecting a map extent is not shown since the map extent is defined by your OpenStreetMap file.


## Terrain import
* Set the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/k.png) to _terrain_ (see the [image](#openstreetmap-import-from-the-server) above).

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_terrain.png)
* Select a map extent for your area of interest as described at the beginning of [OpenStreetMap import from the server](#openstreetmap-import-from-the-server). If the map extent was set before, you can skip this step.
* Optional: toggle Blender System Console to track the progress of download and import of the terrain (_Window → Toggle System Console_).
* Press the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/m.png) to start download and import of the terrain.
* The imported terrain can be dozens of kilometers wide! It makes sence to set the far clipping distance of the 3D View at least to 10 thousand! The setting is located on the right side panel of the Blender _3D View_ (see the [image](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/far_clipping_distance.png)). The panel is toggled with the `N` key. You may also want to increase the far clipping distance of your render cameras.
* You may want to edit the mesh of the imported terrain in the Blender _EDIT_ or _SCULPT_ modes. In the _EDIT_ mode you may find useful [proportional editing](https://docs.blender.org/manual/en/latest/editors/3dview/controls/proportional_editing.html).
* Now you can set the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/k.png) to _OpenStreetMap_ and import OpenStreetMap from the [server](#openstreetmap-import-from-the-server) or from a [local file](#openstreetmap-import-from-a-local-file).


## Image overlay import

The addon supports import of a number of image overlay types:

* _ArcGIS Satellite_: satellite imagery provided by ESRI company. It's required to provide an access token in the addon preferences.
* _Mapbox Satellite_: satellite imagery provided by Mapbox company. It's required to provide an access token in the addon preference.
* _OSM Mapnik_: a general-purpose web map displayed at [openstreetmap.org](http://openstreetmap.org)
* _Mapbox Streets_: a general-purpose web map generated by Mapbox company out of OpenStreetMap data. It's required to provide an access token in the addon preference.
* _Custom URL_: a web map based on a custom URL template. Examples of valid URL templates are given in the dedicated [subsection](#custom-url).

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_overlay.png)

* Set the value of the drop-down list [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/n.png)](#openstreetmap-import-from-the-server) to _image overlay_.
* An image overlay can be projected either on the imported terrain or on a flat mesh created during the overlay import. To project the image overlay on the imported terrain, set the Blender object for the terrain in the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/q.png)](#image-overlay-import). Note that the addon sets the value of the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/q.png)](#image-overlay-import) to the Blender object for the terrain after the terrain import. To project the image overlay on the flat mesh, keep the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/q.png)](#image-overlay-import) unset and select a map extent for your area of interest as described at the beginning of [OpenStreetMap import from the server](#openstreetmap-import-from-the-server).
* Select an image overlay type in the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/v.png).
* If you selected _Mapbox Satellite_ as the image overlay type, be sure to set _Mapbox access token_ in the addon settings as described in the [Installation](#installation).
* If you selected _Custom URL_ as the image overlay type, enter the URL template in the field below the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/v.png). Examples of valid URL templates are given in the dedicated [subsection](#custom-url).
* By default the option _Set default material_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/w.png) is checked. It means that a default Cycles material from the asset pack supplied with the addon will be applied to the Blender MESH object serving as a terrain. The imported image overlay will be used by the _Image Texture_ Cycles node of the Blender material. If that option is unchecked, the imported image overlay can be still found among Blender images in the Blender's _UV/Image Editor_ under the name _overlay_. 
* Press the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png) to start download and import of the image overlay.
* The download progress will be displayed on the Blender _3D View_ area. If a specific image tile was downloaded before and is available in the addon data directory set in the addon preferences, then the cached version of the image tile will be used instead of downloading it again.
* Set the option _Viewport Shading_ to _Material Preview_ or _Rendered_ to see textured terrain. The option is normally located at the top of the Blender 3D View as shown on the [screenshot](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/viewport_shading.png). Normally the terrain texture is projected on the Blender MESH object serving as a terrain. But it can be found any time among Blender images in the Blender's _UV/Image Editor_ under the name _overlay_.


### Custom URL
Two types of the custom URLs are supported:
* A URL template with the symbols _{x}_, _{y}_, _{z}_.
* Mapbox style URL of the form _mapbox://styles/..._

#### A URL template with the symbols _{x}_, _{y}_, _{z}_
This image overlay type is based on a custom URL template, that defines a tiling scheme for the web map. Simply copy and paste the URL template as is. No edit of the URL template is necessary. The template should contain the symbols {z} (zoom level), {x} (horizontal tile coordinate), {y} (vertical tile coordinate). For example:
* `http://tile.openstreetmap.org/{z}/{x}/{y}.png` for the default OSM map at [osm.org](https://www.openstreetmap.org) (also known as Mapnik)
* `http://mt.google.com/vt/lyrs=s&x={x}&y={y}&z={z}` for satellite imagery provided by Google. Important: use it on your own risk since this way of using contradicts the terms of use of Google Maps
* `http://mt.google.com/vt/lyrs=m&x={x}&y={y}&z={z}` for the standard map provided by Google. Important: use it on your own risk since this way of using contradicts the terms of use of Google Maps
* `http://mt.google.com/vt/lyrs=t&x={x}&y={y}&z={z}` for the terrain map provided by Google. Important: use it on your own risk since this way of using contradicts the terms of use of Google Maps

#### Mapbox style URL of the form _mapbox://styles/..._
Design a map style at [studio.mapbox.com](https://studio.mapbox.com). Find your style in the list of styles at [studio.mapbox.com](https://studio.mapbox.com) and press the button _Share your style_:

![Share your style](images/mapbox/mapbox_style_1.png)

In the pop-up window find the section _Developer resources_ and press the button _Copy_ near the label _Style URL_:

![Share your style](images/mapbox/mapbox_style_2.png)

Paste the copied style URL to the related field in the addon panel. Note that you need to set a Mapbox access token in the addon preferences to use a Mapbox style URL.


### Export of terrain texture
An additional action is required to export a terrain texture created as the result of image overlay import.
* Save your Blender file.
* Change Blender's _Editor Type_ to _Image Editor_. 
* In the drop-down list of images select _overlay.png_:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/image_editor_select_image.png)

* Press the button _Unpack Item_:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/image_editor_unpack_item.png)

* In the popup menu select the second option _Write file to current directory (overwrite existing file)_. The texture will be written next to your Blender file.


## GPX import

The addon can import only GPX tracks. GPX routes and way points aren't imported.

A typical workflow is to import the [terrain](#terrain-import) first. Optionally you can import the [satellite imagery](#image-overlay-import) after the terrain import.

* Set the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/n.png) to _gpx_.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_gpx.png)

* Set the path to a GPX track in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/ga.png).

* Check the option ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/gb.png) to project the GPX track on the terrain and ignore vertical coordinates of the track points. A Blender object for the terrain will be set automatically in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/q.png) after the terrain import. Uncheck the option ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/gb.png) to use vertical coordinates of the track points.

* Press the button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png) to import the GPX track. The track will be imported as a Blender curve object.


## Import Settings
The addon comes with reasonable default settings. However you might want to tweak some of them.

![](images/settings.png)

**Import from**<br>
The setting defines if OpenStreetMap data will be imported from the [server](#openstreetmap-import-from-the-server) or from a [local file](#openstreetmap-import-from-a-local-file).
***

**Terrain**<br>
Set a Blender object serving as a terrain to place OpenStreetMap buildings and other objects on the terrain. **Blosm** can download and import terrain data with global coverage and the resolution about 30 meter ([more information](#terrain-import)). An arbitrary Blender MESH object can serve as a terrain. Leave the field blank to place all imported OpenStreetMap objects on the zero level.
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


***
**Import as a single object**<br>

Imported objects are arranged into layers. Those layers (further referred to as _addon layers_) are not to be confused with Blender layers! The addon layers are defined by the settings mentioned above: buildings, roads and paths, railways, water, forests, vegetation.

&#9745; _Import as a single object_ checked<br>

This is the default state of the settings.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_03.png)

OSM elements belonging to a specific addon layer are imported as the single Blender object, so a separate Blender object is created only for each addon layer (not for each OSM element).

_________________________________________________<br>
&#9744; _Import as a single object_ unchecked<br>

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_04.png)

An OSM element is imported as a separate Blender object and parented to a Blender EMPTY object representing the related _addon layer_. A complex building composed of several parts is imported as a single Blender object in the _3D_ mode. Only the building outline is imported for that complex building in the _2D_ mode.

All OSM tags of each imported OSM element are set as Blender custom properties for the related Blender object:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_05.png)

If a Blender object for the terrain is set, the setting _Import as a single object_ is assumed to be checked for the flat addon layers (water, forests, vegetation, roads, railways), but the actual value of that setting is still taken into account for buildings.


***

**Relative to initial import**<br>
If checked, the current import will be made relative to the initial one instead of Blender's zero point, provided that there were previous imports with the Blosm addon. If unchecked, the previous imports will be ignored and the current import will be made relative to Blender's zero point.


## Roads and Paths
Roads and paths are imported as Blender curves with a profile object.

The profile objects for the roads and paths are located in the Blender collection _way_profiles_ . A specific profile object is set for each type of a road or path. The width of the specific road type can be adjusted by editing the related profile object in the following way:
* Select the Blender curve representing the desired road type.
* Go to the curve settings in the properties window to see the name of the Blender object for the curve profile. It's set in the GUI field _Object_ in the _Geometry_ panel and _Bevel_ sub-panel:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/bevel_object_for_roads.png)

* Enable the Blender collection _way_profiles_ in the viewport. Enable the Blender object for the desired profile. The roads profiles are located in the close vicinity of the origin of the Blender coordinate system.
* Select the related road profile and press `Tab` to start editing it the _EDIT_ mode.
* Perform scaling of the profle vertices or simply move them. The corresponding road or path will change interactively as you edit its profile.
* Press `Tab` again to finish editing the road profile.

To convert Blender curves to mesh, select the desired curves, press the right mouse button and select _Convert to Mesh_ in the context menu.


## Tips and Tricks
Set far clipping distance of the 3D View and your render cameras at least to 10 thousand! The imported scene can be dozens of kilometers wide!
***
Take care with large _.osm_ files (hundreds of megabytes and more)! For example, an OSM file used to create the scene of New York center shown on the very top image had the size of 350 Mb. It contained more than 100.000 buildings. It took about 1 hour to import the file. Even larger _.osm_ files may hang up your computer completely.
***
Color and physical material for the walls and the roof aren't set for each building in an OSM file. If they are missing, the addon applies the default Blender materials for the walls and the roof. Those default Blender materials have the names _wall_ and _roof_ respectively.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/import_osm_02.png)

You can edit the Blender materials _wall_ and _roof_ or replace them with your own.

### Custom map projections
Note. Unfortunately it works only in Blender 2.8x due to external dependencies introduced in the recent version of the binaries used by the _bpyproj_ addon. Some technical details can be found [here](https://github.com/JeremyBYU/bpyproj/issues/18#issuecomment-1099333797).

To use a custom map projection defined by a SRID (e.g. _EPSG:3857_) or by PROJ.4 parameters (e.g. _+proj=tmerc +a=6378137 +b=6378137 +lat_0=55.752 +lon_0=37.618 +k_0=1 +x_0=0 +y_0=0 +units=m_) install and activate the [bpyproj](https://github.com/prochitecture/bpyproj/releases/download/v1.0.4/bpyproj.zip) addon. Extra GUI fields will appear at the bottom part of the _Blosm_ GUI panel. To return the default _Blosm_ projection simply deactivate the _bpyproj_ addon. See the _bpyproj_ [documentation](https://github.com/prochitecture/bpyproj/blob/master/README.md) for additional details.

## Limitations
* Hipped roofs are supported only for a quadrangle building outline
* Only simple diffuse materials are applied to the imported objects at the moment.

## Links and Contacts
* [**Blosm** addon](https://prochitecture.gumroad.com/l/blender-osm)
* e-mail: [prokitektura+support@gmail.com](mailto:prokitektura+support@gmail.com)
* facebook: [@prochitecture](https://www.facebook.com/prochitecture)
* twitter: [@prochitecture](https://twitter.com/prochitecture)
* blenderartists.org: [thread](https://blenderartists.org/forum/showthread.php?334508-Addon-blender-osm-OpenStreetMap-and-terrain-for-Blender)
<br>post questions, nice renderings created with the addon and your experience with the addon
* bugs and feature requests: [issues](https://github.com/vvoovv/blosm/issues)

