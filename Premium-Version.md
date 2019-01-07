[![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/blosm.png)](https://gumroad.com/l/blosm)

## Contents
* [Introduction](#introduction)
* [Installation](#installation)
* [OpenStreetMap import from the server](#openstreetmap-import-from-the-server)
* [OpenStreetMap Import from a local file](#openstreetmap-import-from-a-local-file)
* [Setup script and Blender file with materials](#setup-script-and-blender-file-with-materials)
* [Using custom textures](#using-custom-textures)
* [Image overlay import](#image-overlay-import)
  * [Custom URL](#custom-url)
* [Terrain import](#terrain-import)
* [Links and Contacts](#links-and-contacts)

## Introduction
This page contains documentation for the premium version of the blender-osm addon: **blender-osm (premium)**.

In addition to the [[features | Documentation#introduction]] of base version the premium version provides:
* Import of buildings from OpenStreetMap with default materials, tileable building textures and UV-mapping applied.
* Default materials and textures to mimic lit windows for a late evening setting
* Options to use custom tileable building textures (e.g. from textures.com)
* Satellite imagery and web maps projected on a terrain

Subsequent releases will include more details and variability for imported buildings and other features depending on user feedback.

Important notice: the addon does not provide real textures for each imported building!

Important notice: materials with textures aren't exported to external formats at the moment since they are designed for Cycles rendering engine!

Buy the addon at [gumroad.com](https://gumroad.com/l/blosm)!

By purchasing the addon you support the addon development. All customers will get the addon source code under GPL license! All default textures and materials supplied with addon are released under the CC0 (public license)!


## Installation
The addon requires at least Blender 2.76, but it makes sense to use the latest official stable version of Blender from https://www.blender.org/download/.

[Buy](https://gumroad.com/l/blender-osm) the addon at [gumroad.com](https://gumroad.com/l/blosm). You will get two zip archives:
* _blender-osm.zip_. Do not unpack it! If you are on Mac and it unpacked the file automatically, compress the folder back to _blender-osm.zip_.
* _assets.zip_. Unpack it to some location at your hard drive. It contains default materials and textures, material templates, custom setup scripts. It will be referred to as _asset pack_. 

Install the addon via the usual Blender way:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/installation_premium.png)
* Important! Delete the base version or the previous version of the addon if you have one:
    * _File → User Preferences... → Addons_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/a.png)
    * Type _osm_ in the search box ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/b.png) in the top left corner of the _Addons_ tab to find the addon
    * Press _Remove_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/d.png) button in the GUI box with the header _Import-Export: Import OpenStreetMap (.osm)_
    * Press _Save User Settings_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/ia.png) in the _Blender User Preferences_ window.
    * Restart Blender
* _File → User Preferences... → Addons ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/a.png) → Install from File..._ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/ib.png)
* Find the file _blender-osm.zip_ in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable an addon_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/c.png)
* Set a directory to store downloaded OpenStreetMap, terrain, satellite imagery and web map files by pressing the button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/e.png). It makes sense to create a special directory for that. It's strongly recommended to uncheck the option _Relative Path_ in the file dialog when setting that directory as shown [here](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/relative_path.png).
* It's recommended to set the directory with the content of the asset pack supplied with the addon. Set it by pressing the button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/f.png). Choose the top-level directory where the files _building_materials.blend_ and _vegetation.blend_ are located. It's possible to override that setting in the addon GUI.
* To use satellite imagery and web maps provided by Mapbox company, enter your Mapbox access token in the field _Mapbox access token_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/g.png). If don't have it, press the button _Get it!_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/h.png) to get one for free. See the instruction [[Getting Mapbox access token]] how to get it.
* Press _Save User Settings_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/ia.png) in the _Blender User Preferences_ window.
* Set the render engine to _Cycles_ in the header of the Blender window (see the [screenshot](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/render_engine.png)), since all default materials from the asset pack supplied with the addon were prepared for the _Cycles_ rendering engine.
* Set the value of the drop-down list _Viewport Shading_ to _Material_ or _Rendered_ to see textured scene. The option is located at the bottom of the Blender 3D View as shown on the [screenshot](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/viewport_shading.png).
* Perform a quick test of **blender-osm (premium)**. The addon GUI is located on the `osm` tab ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/r.png) of the left side panel of the Blender _3D View_ (see the [image](#openstreetmap-import-from-the-server) below). The panel is also known as _Tool shelf_ and toggled with the `T` key. Press the button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/q.png) and select the Blender file _assets/materials.blend_ from the asset pack supplied with the addon. Press the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/m.png). In a few seconds the skyscraper district of Moscow should appear in Blender.
* An important note for users of the Blender 2.80 Beta. The addon GUI is located on the `osm` tab of the _right_ side panel of the Blender _3D View_. The panel is toggled with the `N` key.

## OpenStreetMap import from the server
![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_osm_from_server_premium.png)

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_osm_from_server_premium2.png)

Before proceeding to import, note that the addon has 3 modes of operation set by the toggle button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/p.png):
* _3D realistic_ (the default mode): buildings are imported with textures; satellite imagery and web maps can be projected on a terrain.
* _3D simple_: this mode turns the premium version into base one. Please refer to the [[documentation | Documentation]] of the base version of the addon. In particular, toggle this mode to import roads and paths as Blender curves with a profile object.
* _2D_: this mode is also from the base version of the addon. Please refer to the [[documentation | Documentation]] of the base version of the addon.

Follow the steps below to import textured buildings in the _3D realistic_ mode:

* Press the button _select_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/j.png) to select a map extent for your area of interest. A browser window pops up with the special page to select the map extent. Follow the instructions on the webpage. At the end of this step you will have a string with coordinates copied to the clipboard. Now return back to Blender.
* Press the button _paste_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/k.png) to paste the coordinates of your area of interest.
* Press the button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/q.png) and select the Blender file _assets/materials.blend_ from the asset pack supplied with the addon. The file contains materials with textures that will be applied to imported buildings.
* If you want to place OpenStreetMap buildings and other objects on the terrain, download and import the terrain first by setting the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/l.png) to _terrain_. Further details about terrain download and import can be found [here](#terrain-import). At the end of terrain import a Blender object for the terrain will be set automatically in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png). You can also set a Blender object for the terrain imported before. Actually an arbitrary Blender MESH object can be set as a terrain in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png). Leave that field blank to place all imported OpenStreetMap objects on the zero level.
* You can import satellite imagery or web maps any time before or after OpenStreetMap import. Please refer to the documentation section [Image overlay import](#image-overlay-import) for details.
* To assign materials for a late evening setting to the imported buildings, set a value of the field _Percentage of lit windows_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/s.png) between 1 and 100. As its name implies, it defines approximately, how many windows of the imported buildings will be lit. The value of 30 percent normally gives nice looking scene. It's also possible to change the percentage of lit windows after the import of buildings and see the effect immediately. Keep the value of the field set to zero to assign the materials without light emission (i.e. for a day setting). Note, that if the percentage of lit windows was set to zero before the import, any change of the field won't produce any effect after the import.
* Optional. **blender-osm (premium)** comes with reasonable default settings. However you might want to tweak some of them as described in the [[documentation | Documentation#import-settings]] of the base version.
* Optional: toggle Blender System Console to track the progress of download and import of OpenStreetMap (_Window → Toggle System Console_).
* Press the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/m.png) to start download and import of OpenStreetMap data.
* The imported scene can be dozens of kilometers wide! It makes sense to set the far clipping distance of the 3D View at least to 10 thousand! The setting is located on the right side panel of the Blender _3D View_ (see the [image](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/far_clipping_distance.png)). The panel is also known as _Properties region_ and toggled with the `N` key. You may also want to increase the far clipping distance of your render cameras.
* Enjoy the imported scene!


## OpenStreetMap import from a local file
* Important! Do not forget to set a directory in the addon preferences to store downloaded OpenStreetMap and terrain files as described in the [installation instructions](#installation). The directory is set in the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/e.png)](#installation) on the [image](#installation) above.
* Set the value of the drop-down list [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/n.png)](#installation) to _file_ (see the [image](#openstreetmap-import-from-the-server) above).
* Select an OpenStreetMap file on your local disk by pressing the button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/u.png) as shown on the image below:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_osm_from_file_premium.png)

* The rest of the steps is the same as for the [OpenStreetMap import from the server](#openstreetmap-import-from-the-server). Note that the GUI for selecting a map extent is not shown since the map extent is defined by your OpenStreetMap file.


## Setup script and Blender file with materials
A setup script can be set in the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/tb.png)](#openstreetmap-import-from-the-server). It defines how materials from the Blender file set in the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/q.png)](#openstreetmap-import-from-the-server) are applied to imported buildings depending on attributes of each building.

If no setup script is set, the default one is used. A number of setup scripts can be found in the asset pack in the directory _assets/setup_:

* <i>uv_only.py</i>: assigns UV-coordinates to the imported buildings without setting materials
* <i>neoclassical.py</i>: applies textures with neoclassical facades to all kinds of residential buildings
* <i>premium_default.py</i>: the default setup script used, if no setup script is set in the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/tb.png)](#openstreetmap-import-from-the-server)

If you are familiar with coding in Python and OpenStreetMap tagging, you can try to customize any of the supplied setup scripts to suit your needs.

Below is the simplified description, how materials in the Blender file from the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/q.png)](#openstreetmap-import-from-the-server) are assigned to each imported building in the default setup script <i>premium_default.py</i>.

If a building is marked in OpenStreetMap as the commercial one (e.g. it contains offices), the addon tries to import the following groups of materials:
* <i>commercial_ground_level.1</i>, <i>commercial_ground_level.2</i> and up to <i>commercial_ground_level.20</i>
* <i>commercial.1</i>, <i>commercial.2</i> and up to <i>commercial.20</i>
* <i>commercial_ground_level_emission.1</i>, <i>commercial_ground_level_emission.2</i> and up to <i>commercial_ground_level_emission.20</i> (imported if the value of the field _Percentage of lit windows_ [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/s.png)](#openstreetmap-import-from-the-server) isn't zero)
* <i>commercial_emission.1</i>, <i>commercial_emission.2</i> and up to <i>commercial_emission.20</i> (imported if the value of the field _Percentage of lit windows_ [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/s.png)](#openstreetmap-import-from-the-server) isn't zero)

If a specific material isn't available in the Blender file from the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/q.png)](#openstreetmap-import-from-the-server), a warning is printed in the Blender Csonsole.

A material <i>commercial_ground_level.N</i> (where _N_ is a number between 1 and 20) is assigned to a building facade that starts from the ground level. A material <i>commercial.N</i> is assigned to a building facade that starts one or more levels above the ground.

Materials <i>commercial_ground_level.1</i> and <i>commercial.1</i> will be assigned to the facades of the first imported commercial building. Materials <i>commercial_ground_level.2</i> and <i>commercial.2</i> will be assigned to the next imported commercial building and so on until the maximum number of available materials for the commercial buildings is reached. Then the count starts again from 1. That maximum number can take any value between 1 and 20.

Materials <i>commercial_ground_level_emission.N</i> and <i>commercial_emission.N</i> are assigned to the building facades instead of the materials <i>commercial_ground_level.N</i> and <i>commercial.N</i>, if the value of the field _Percentage of lit windows_ [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/s.png)](#openstreetmap-import-from-the-server) isn't zero.

In the same way materials are assigned to buildings marked in OpenStreetMap as residential (e.g. a building with appartments or a private house). The names of the materials in that case are <i>residential_ground_level.N</i>, <i>residential.N</i>, <i>residential_ground_level_emission.N</i>, <i>residential_emission.N</i>.

Default _commercial_, _residential_ and _neoclassical_ groups of materials in the Blender file _assets/material.blend_ are designed with two layers of textures:
* the lower texture layer: a seamless texture representing wall cladding (brick or plaster)
* the upper texture layer: a trasparent texture with windows, balconies and some facade decorations placed above the lower texture representing the wall cladding

The final diffuse color of the wall cladding of a building facade is influenced by the color assigned by the addon to the vertices that constitute the facade in question. If the wall color is set for a building in OpenStreetMap, then it is assigned to the vertices of the building. Otherwise, a color from the list of predefined colors given in the setup script is assigned to the vertices of the building.


## Using custom textures
It's possible to use custom textures (e.g. from textures.com) instead of the default ones. Please refer to the dedicated page [[Using custom textures]]


## Image overlay import

The addon supports import of a number of image overlay types:

* _Mapbox Satellite_: satellite imagery provided by Mapbox company
* _OSM Mapnik_: a general-purpose web map displayed at [openstreetmap.org](http://openstreetmap.org)
* _Mapbox Streets_: a general-purpose web map generated by Mapbox company out of OpenStreetMap data. The web map can be seen [here](https://www.mapbox.com/help/mapbox-with-openlayers/).
* _Custom URL_: a web map based on a custom URL template. Examples of valid URL templates are given in the dedicated [subsection](#custom-url).

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_overlay.png)

* Set the value of the drop-down list [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/l.png)](#openstreetmap-import-from-the-server) to _image overlay_ (see the [image](#openstreetmap-import-from-the-server) above).
* An image overlay can be projected either on the imported terrain or on a flat mesh created during the overlay import. To project the image overlay on the imported terrain, set the Blender object for the terrain in the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png)](#image-overlay-import). Note that the addon sets the value of the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png)](#image-overlay-import) to the Blender object for the terrain after the terrain import. To project the image overlay on the flat mesh, keep the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png)](#image-overlay-import) unset and select a map extent for your area of interest as described at the beginning of [OpenStreetMap import from the server](#openstreetmap-import-from-the-server).
* Select an image overlay type in the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/v.png).
* If you selected _Mapbox Satellite_ as the image overlay type, be sure to set _Mapbox access token_ in the addon settings as described in the [Installation](#installation).
* If you selected _Custom URL_ as the image overlay type, enter the URL template in the field below the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/v.png). Examples of valid URL templates are given in the dedicated [subsection](#custom-url).
* By default the option _Set default material_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/w.png) is checked. It means that a default Cycles material from the asset pack supplied with the addon will be applied to the Blender MESH object serving as a terrain. The imported image overlay will be used by the _Image Texture_ Cycles node of the Blender material. If that option is unchecked, the imported image overlay can be still found among Blender images in the Blender's _UV/Image Editor_ under the name _overlay_. 
* Press the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/m.png) to start download and import of the image overlay.
* The download progress will be displayed on the Blender _3D View_ area. If a specific image tile was downloaded before and is available in the addon data directory set in the addon preferences, then the cached version of the image tile will be used instead of downloading it again.
* Enjoy the imported image overlay! Normally it is projected on the Blender MESH object serving as a terrain. But it can be found any time among Blender images in the Blender's _UV/Image Editor_ under the name _overlay_.


### Custom URL
This image overlay type is based on a custom URL template, that defines a tiling scheme for the web map. The template should contain the symbols _{z}_ (zoom level), _{x}_ (horizontal tile coordinate), _{y}_ (vertical tile coordinate). For example:
* `http://tile.openstreetmap.org/{z}/{x}/{y}.png` for the default OSM map at [osm.org](https://www.openstreetmap.org) (also known as Mapnik)
* `http://mt.google.com/vt/lyrs=s&x={x}&y={y}&z={z}` for satellite imagery provided by Google. Important: use it on your own risk since this way of using contradicts the terms of use of Google Maps
* `http://mt.google.com/vt/lyrs=m&x={x}&y={y}&z={z}` for the standard map provided by Google. Important: use it on your own risk since this way of using contradicts the terms of use of Google Maps
* `http://mt.google.com/vt/lyrs=t&x={x}&y={y}&z={z}` for the terrain map provided by Google. Important: use it on your own risk since this way of using contradicts the terms of use of Google Maps


## Terrain import
* Set the value of the drop-down list [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/l.png)](#openstreetmap-import-from-the-server) to _terrain_ (see the [image](#openstreetmap-import-from-the-server) above).

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_terrain_premium.png)
* Select a map extent for your area of interest as described at the beginning of [OpenStreetMap import from the server](#openstreetmap-import-from-the-server). If the map extent was set before, you can skip this step.
* Optional: toggle Blender System Console to track the progress of download and import of the terrain (_Window → Toggle System Console_).
* Press the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/m.png) to start download and import of the terrain.
* The imported terrain can be dozens of kilometers wide! It makes sense to set the far clipping distance of the 3D View at least to 10 thousand! The setting is located on the right side panel of the Blender _3D View_ (see the [image](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/far_clipping_distance.png)). The panel is also known as _Properties region_ and toggled with the `N` key. You may also want to increase the far clipping distance of your render cameras.
* You may want to edit the mesh of the imported terrain in the Blender _EDIT_ or _SCULPT_ modes. In the _EDIT_ mode you may find useful [proportional editing](https://docs.blender.org/manual/en/dev/editors/3dview/object/editing/transform/control/proportional_edit.html#edit-mode).
* You can import satellite imagery or web maps and project them automatically on the terrain. Set the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/l.png) to _image overlay_ and refer to the documentation section [Image overlay import](#image-overlay-import) for details.
* Set the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/l.png) back to _OpenStreetMap_ and import OpenStreetMap from the [server](#openstreetmap-import-from-the-server) or from a [local file](#openstreetmap-import-from-a-local-file).

## Links and Contacts
* [**blender-osm (premium)** addon](https://gumroad.com/l/blosm)
* e-mail: [prokitektura+support@gmail.com](mailto:prokitektura+support@gmail.com)
* facebook: [prokitektura](https://www.facebook.com/prokitektura)
* twitter: [@prokitektura](https://twitter.com/prokitektura)
* blenderartists.org: [thread](https://blenderartists.org/forum/showthread.php?334508-Addon-blender-osm-OpenStreetMap-and-terrain-for-Blender)
<br>post questions, nice renderings created with the addon and your experience with the addon
* bugs and feature requests: [issues](https://github.com/vvoovv/blender-osm/issues)