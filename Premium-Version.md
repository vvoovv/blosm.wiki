[![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/blosm.png)](https://gumroad.com/l/blosm)

## Contents
* [Introduction](#introduction)
* [Installation](#installation)

## Introduction
This page contains documentation for the premium version of the blender-osm addon.

In addition to the [[features | Documentation#introduction]] of base version the premium version provides:
* Assignment of UV-coordinates and default materials with diffuse tileable building textures
* Default materials and textures to mimic lit windows for a late evening setting
* Options to use custom tileable building textures (e.g. from textures.com)
* Satellite imagery and web maps projected on a terrain

Subsequent releases will include import of forests, more details and variability for building and other features depending on user feedback.

Import notice: the addon does not provide real textures for each imported building!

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
* Perform a quick test of **blender-osm (premium)**. The addon GUI is located on the `osm` tab ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/h.png) of the left side panel of the Blender _3D View_ (see the [image](#openstreetmap-import-from-the-server) below). The panel is also known as _Tool shelf_ and toggled with the `T` key. Simply press the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/i.png). In a few seconds the skyscraper district of Moscow should appear in Blender.