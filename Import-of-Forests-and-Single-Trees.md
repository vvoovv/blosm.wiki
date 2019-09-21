[![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/sakhalin.png)](https://gumroad.com/l/blosm)

## Basic usage
To import forests and separate trees simply check the option ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/ta.png) _Import forests and separate trees_ (see the image below):

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_osm_from_server_premium.png)

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_osm_from_server_premium2.png)

At the moment only one setting is available for the import of forests and single trees: _The number of trees per hectare_ (see the image below). One hectare is equal to 10,000 square meters, e.g. a plot 100m x 100m.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/forest_settings.png)

Please note that large forests typically contain millions of trees. So it makes sense to decrease significantly the number of trees per hectare for that case.

If the terrain is set in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/q.png), forests and single trees will be planted on the terrain. If the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/q.png) is preserved empty, a flat terrain will be created by the addon and forests and single trees will be planted on the flat terrain.

After pressing the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png) and rendering the result of the import, you should get an image similar to the one at the top of this page.

## Basic settings
Please note that the total number of forest trees displayed in the Blender 3D View can't exceed 10 thousand for performance reasons. The number of trees displayed in the 3D View is defined by the integer percentage of trees to be displayed rather than the exact number. That means that no tree is displayed if the total number of forest trees is above one million. However all trees will be rendered by Blender. To change the percentage of forest trees displayed in the Blender 3D View, select the terrain, activate the tab _Particles_ in the _Properties_ window, find the panel _Viewport Display_ and the field _Amount_ (see the image below).

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/particles_display.png)

To change the total number of forests trees (i.e. the forests trees to be rendered) select the terrain, activate the tab _Particles_ in the _Properties_ window, find the panel _Emission_ and the field _Number_ (see the image below).

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/particles_number.png)

## Advanced settings
At the moment only one model of the low-polygon tree is supplied with the _blender-osm_ addon. It's located in the file _vegetation.blend_ of the asset pack. To use your own tree models for the imported forests and single trees, open the file _vegetaton.blend_ and create or import your own tree models. Set the rotation angle along the Y-axis to 90 degrees for each of your own tree models. Do the following actions for each of your models for that:
* Select the model
* Activate the tab _Object_ in the _Properties_ window, find the panel _Transform_ and the field _Y_ under the column _Rotation_ (see the image below):

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/object_rotation_y.png)
* Set the field value to 90 degress.

Finally add your own models to the Blender group _trees_ as described below:
* Select your models one after another holding the key `SHIFT`. At the end all your models should be in the selected state.
* Select the the model _pine low poly_ still holding the key `SHIFT`. That action makes the model _pine low poly active_ and preserve the selected state for your own models
* Press `SHIFT`+`CTRL`+`G` and select _trees_ in the popup window
* Save the file _vegetation.blend_

Your own tree models will be used for subsequent imports of forest and single trees from OpenStreetMap.

To prevent a tree model from participating in the import of forests and single trees, remove the model from the Blender group _trees_: select the model in question, press `CTRL`+`ALT`+`G`and select _trees_ in the popup window.

It's possible to specify how often your tree models appear in the imported forests. Select the terrain after the OpenStreetMap import. Activate the tab _Particles_ in the _Properties_ window, find the panel _Render_ and the one-column table where all tree models from the Blender group _trees_ are list with their relative weights (see the image below). Select the desired entry with the name of the tree model in the table and enter its relative weight. A large weight of the tree model means that the tree model will be used more often in the forest.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/particles_dupli_group_count.png)