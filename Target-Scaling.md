## Introduction
The plugin helps to get the right dimensions for your model in Blender. The way it works can be explained by the following usage scenario:
* [[Import | Import OpenStreetMap (.osm)]] an OpenStreetMap file that covers the area relevant to your model
* Mark the target edge on the imported OSM object that corresponds to a specific edge of your model
* Mark the corresponding edge on your model
* Scaling will be applied to your entire model, so the length of the marked edge of your model will be equal to the length of the marked OSM edge  

## Installation
Download the latest version of the plugin [target_scaling.py](https://raw.githubusercontent.com/vvoovv/blender-geo/master/target_scaling.py) and install it via the usual Blender way:
* _File → User Preferences... → Addons → Install from File..._
* Find the file in your file system and press _Install from File..._ button
* Enable the plugin by checking the _Enable an addon_

## Usage
* Mark the target edge by pressing the _Select a target edge_ button at the _Target Scaling_ panel on the _Tool_ shelf. The target edge should correspond to a specific edge of your model. This step is performed in the Blender _Edit mode_

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/target_scaling_01.png)
* Set appropiate pivot center for scaling
* Mark the corresponding edge on your model by pressing the _Perform mesh scaling_ button at the _Target Scaling_ panel on the _Tool_ shelf. This step is performed in the Blender _Edit mode_

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/target_scaling_02.png)

Scaling will be applied to your entire model in the _Edit mode_, so length of the marked edge of your model will be equal to the length of the marked OSM edge 