## Introduction
The plugin provides functionality to assign latitude, longitude and rotation angle to a Blender model, in other words to [[georeference | Georeferenced-Blender-Scene]] the Blender model. This is achieved by moving and rotating the Blender model over OpenStreetMap data imported with the [[Import OpenStreetMap (.osm)]] plugin.

## Installation
Download the latest version of the plugin [osm_georeferencing.py](https://raw.githubusercontent.com/vvoovv/blender-geo/master/osm_georeferencing.py) and install it via the usual Blender way:
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the plugin by checking the _Enable an addon_

## Preparation
Install the [[Import OpenStreetMap (.osm)]] plugin and read how to use it.

Place all Blender objects related to your model under a parent Blender object.

It is recommended to center your model around the origin of the Blender global coordinate system.

## Usage
* Import a _.osm_ file that covers the area relevant to your model
* Set the ortographic top camera view by pressing _7_ and _5_ keys on the _numpad_
* Select the top parent object for your model
* Press the _Set original position_ button at the _Georeferencing_ panel on the _Tool_ shelf:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/georeferencing_01.png)
* Move and rotate the top parent object for your model over the imported OSM objects until the model is placed at the appropriate location.
* Press _Perform georeferencing_ button at the _Georeferencing_ panel on the _Tool_ shelf:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/georeferencing_02.png)

The model is brought to the original position set by pressing the _Set original position_ button.

Finally, the following custom properties are set for the active Blender scene:
* _latitude_ and _longitude_, that correspond to the the origin of the Blender global coordinate system
* _heading_ (rotation angle)

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/georeferencing_03.png)

If you would like to move your model after georeferencing, you will need to perform georeferencing again. 