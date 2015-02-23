## Introduction
The addon imports GPS tracks from a file in the GPX format (_.gpx_) as a sequence of Blender edges. Elevation from a track can be used to assign z-coordinate of each point of the track. Either new custom properties _latitude_ and _longitude_ are set for the active Blender scene or previous values of the custom properties _latitude_ and _longitude_ are kept. In either case the Blender scene is said to be [[georeferenced | Georeferenced-Blender-Scene]].


## Installation
Download the latest version of the addon [io_import_scene_gpx.py](https://raw.githubusercontent.com/vvoovv/blender-geo/master/io_import_scene_gpx.py) and install it via the usual Blender way:
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the addon by checking the _Enable an addon_


## Usage
* _File → Import → GPX (.gpx)_
* Find a GPX file in your file system
* If _Ignore existing georeferencing_ checkbox is checked, existing [[georeferencing | Georeferenced-Blender-Scene]] is ignored and a new one is maked
* Uncheck _Use elevation for z-coordinate_ to ignore elevation from the track and make the imported track flat


## Donations
If you find the addon useful, please consider making a donation:

[![Please donate](https://www.paypalobjects.com/en_US/GB/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=NNQBWQ6TH2N7N)


## Details

The [transverse Mercator projection](http://en.wikipedia.org/wiki/Transverse_Mercator_projection) with the central meridian coming through the center of the imported area is used for the import. The projection choice is explained by the negligible size distortion in the vicinity of the central meridian.