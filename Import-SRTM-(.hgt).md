## Introduction
The plugin imports digital elevation model data from files in the SRTM format (_.hgt_). Either new custom properties _latitude_ and _longitude_ are set for the active Blender scene or previous values of the custom properties _latitude_ and _longitude_ are kept. In either case the Blender scene is said to be [[georeferenced | Georeferenced-Blender-Scene]].

## Installation
Download the latest version of the plugin [io_import_scene_srtm.py](https://raw.githubusercontent.com/vvoovv/blender-geo/master/io_import_scene_srtm.py) and install it via the usual Blender way:
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the plugin by checking the _Enable an addon_

## Preparation
* Download _.hgt_ files for the area of interest from the [USGS server](http://dds.cr.usgs.gov/srtm/version2_1/SRTM3/).
<br>Each _.hgt_ file covers one degree by one degree in latitude and longitude. Sample spacing for individual data points is 3 arc-seconds in latitude and longitude. The latitude and longitude in the name of a _.hgt_ file refer to the longitude and latitude of the lower-left (southwest) corner of the file area. Documentation with all information related to _.hgt_ files can downloaded [here](http://dds.cr.usgs.gov/srtm/version2_1/Documentation/SRTM_Topo.pdf).
* Unzip all downloaded _.hgt_ files
<br>All _.hgt_ files must be in the same directory.

## Usage
* _File → Import → SRTM (.hgt)_
* Find the directory with the _.hgt_ files in your file system
* If necessary change import options described below
* Depending on the import options, select the _.hgt_ file
* Press _Import SRTM_ button

## Import options