[![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/blosm.png)](https://gumroad.com/l/blosm)

## Contents
* [Introduction](#introduction)
* [Installation](#installation)

## Introduction
This page contains documentation for the premium version of the blender-osm addon (**blender-osm (premium)**).

In addition to the [[features | Documentation#introduction]] of base version the premium version provides:
* Import of buildings from OpenStreetMap with default materials, tileable building textures and UV-mapping applied.
* Default materials and textures to mimic lit windows for a late evening setting
* Options to use custom tileable building textures (e.g. from textures.com)
* Satellite imagery and web maps projected on a terrain

Subsequent releases will include import of forests, more details and variability for buildings and other features depending on user feedback.

Important notice: the addon does not provide real textures for each imported building!

Get the addon for $!

By buying the addon you support the addon development. All customers will get the addon source code under GPL license! All default textures and materials supplied with addon are released under the CC0 (public license)!


## Installation
The addon requires at least Blender 2.76, but it makes sense to use the latest version of Blender.

[Buy](https://gumroad.com/l/blender-osm) the addon for $. You will get two zip archives:
* _blender-osm.zip_. Do not unpack it! If you are on Mac and it unpacked the file automatically, compress the folder back to _blender-osm.zip_.
* _assets.zip_. Unpack it to some location at your hard drive. It contains, default materials and textures, material templates, custom setup scripts. It will be referred to as _asset pack_. 

Install the addon via the usual Blender way:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/installation_premium.png)
* Important! Delete the base version or the previous version of the addon if you have one:
    * _File → User Preferences... → Addons_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/a.png)
    * Type _osm_ in the search box ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/b.png) in the top left corner of the _Addons_ tab to find the addon
    * Press _Remove_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/c.png) button in the GUI box with the header _Import-Export: Import OpenStreetMap (.osm)_
    * Press _Save User Settings_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/i.png) in the _Blender User Preferences_ window.
    * Restart Blender
* _File → User Preferences... → Addons ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/a.png) → Install from File..._ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/d.png)
* Find the file _blender-osm.zip_ in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable an addon_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/e.png)
* Set a directory to store downloaded OpenStreetMap, terrain, satellite imagery and web map files by pressing the button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/f.png). It makes sense to create a special directory for that. It's strongly recommended to uncheck the option _Relative Path_ in the file dialog when setting that directory as shown [here](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/relative_path.png).
* To use satellite imagery and web maps provided by Mapbox company, enter your Mapbox access token in the field _Mapbox access token_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/g.png). If don't have it, press the button _Get it!_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/h.png) to get one for free. See the instruction [[Getting Mapbox access token]] how to get it.
* Press _Save User Settings_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/i.png) in the _Blender User Preferences_ window.
* Perform a quick test of **blender-osm (premium)**. The addon GUI is located on the `osm` tab ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/r.png) of the left side panel of the Blender _3D View_ (see the [image](#openstreetmap-import-from-the-server) below). The panel is also known as _Tool shelf_ and toggled with the `T` key. Simply press the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/m.png). In a few seconds the skyscraper district of Moscow should appear in Blender.

## OpenStreetMap import from the server
![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_osm_from_server_premium.png)

Before proceeding to import, note that the addon has 3 modes of operation set by the toggle button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/p.png):
* _3D realistic_ (the default mode): buildings are imported with textures; satellite imagery and web maps can be projected on a terrain
* _3D simple_: this mode turns the premium version into base version. Please refer to the [[documentation | Documentation]] of the base version of the addon. In particular, toggle this mode to import roads and paths as Blender curves with a profile object
* _2D_: this mode is also from the base version of the addon. Please refer to the [[documentation | Documentation]] of the base version of the addon.

Follow the steps below to import textured buildings in the _3D realistic_ mode:

* Press the button _select_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/j.png) to select a map extent for your area of interest. A browser window pops up with the special page to select the map extent. Follow the instructions on the webpage. At the end of this step you will have a string with coordinates copied to the clipboard. Now return back to Blender.
* Press the button _paste_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/k.png) to paste the coordinates of your area of interest.
* Press the button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/q.png) and select the Blender file _assets/materials.blend_ from the asset pack supplied with the addon. The file file contains materials with textures that will be applied to imported buildings.
* If you want to place OpenStreetMap buildings and other objects on the terrain, download and import the terrain first by setting the value of the drop-down list ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/l.png) to _terrain_. Further details about terrain download and import can be found [here](#terrain-import). At the end of terrain import a Blender object for the terrain will be set automatically in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png). You can also set a Blender object for the terrain imported before. Actually an arbitrary Blender MESH object can be set as a terrain in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png). Leave that field blank to place all imported OpenStreetMap objects on the zero level.
* You can import satellite imagery or web maps any time before or after OpenStreetMap import. Please refer to the documentation section [Overlay Import](#overlay-import) for details.
* **blender-osm (premium)** comes with reasonable default settings. However you might want to tweak some of them as described in [Import Settings](#import-settings)
* Optional: toggle Blender System Console to track the progress of download and import of OpenStreetMap (_Window → Toggle System Console_).
* Press the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/m.png) to start download and import of OpenStreetMap data.
* The imported scene can be dozens of kilometers wide! It makes sence to set the far clipping distance of the 3D View at least to 10 thousand! The setting is located on the right side panel of the Blender _3D View_ (see the [image](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/far_clipping_distance.png)). The panel is also known as _Properties region_ and toggled with the `N` key. You may also want to increase the far clipping distance of your render cameras.
* Enjoy the imported scene!