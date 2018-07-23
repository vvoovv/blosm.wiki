The content below is no more relevant! Road and paths are now imported as Blender curves with a profile profile object set as the bevel object for the curve.

***

Currently OpenStreetMap roads and paths are import as Blender edges. There is an easy method to add some width to them. The **blender-osm** addon will do the job automatically in a next release.

Download [bevel_object_for_roads.blend](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/assets/bevel_object_for_roads.blend).

Append the Blender curve _road_profile_ from the file _bevel_object_for_roads.blend_:
* File -> Append
* Uncheck _Active Layer_ on the left side of the file dialog
* Navigate to _bevel_object_for_roads.blend_, the select _Object_, then _road_profile_

The Blender curve _road_profile_ will be imported to the second Blender layer.

Select the Blender object for the imported roads and paths and convert it to a Blender curve by pressing `ALT C`.

Keep the Blender object for the imported roads and paths selected. Go to the curve settings in the properties window and set _road_profile_ as a bevel object as shown on the image below:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/bevel_object_for_roads.png)

Change the shape of _road_profile_ in the _EDIT_ mode. The imported roads and paths will be updated accordingly when you return back to the _OBJECT_ mode.

Convert the Blender curve for the imported roads and paths back to Blender mesh by pressing `ALT C`.