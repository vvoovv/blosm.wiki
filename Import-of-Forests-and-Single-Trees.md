[![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/sakhalin.png)](https://gumroad.com/l/blosm)

To import forests and separate trees simply check the option ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/ta.png) _Import forests and separate trees_ (see the image below):

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_osm_from_server_premium.png)

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_osm_from_server_premium2.png)

At the moment only one setting is available for the import of forests and single trees: _The number of trees per hectare_ (see the image below). One hectare is equal to 10,000 square meters, e.g. a plot 100m x 100m.

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/forest_settings.png)

Please note that large forests typically contain millions of trees. So it makes sense to decrease significantly the number of trees per hectare for that case.

If the terrain is set in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png), forests and single trees will be planted on the terrain. If the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/o.png) is preserved empty, a flat terrain will be created by the addon and forests and single trees will be planted on the flat terrain.

After pressing the button _import_ ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/m.png) and rendering the result of the import, you should get an image similar to the one at the top of this page.

Please note that the total number of forest trees displayed in the Blender 3D View can't exceed 10 thousand for performance reasons. The number of trees displayed in the 3D View is defined by the integer percentage of trees to display rather than the exact number. That means that no tree is displayed for the total number of forest trees above one million. However all trees will be rendered by Blender. To change the percentage of forest trees displayed in the Blender 3D View, select the terrain, activate the tab _Particles_ in the _Properties_ window, find the panel _Display_ and the field _Display_ (see the image below).

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/particles_display.png)

To change the total number of forests trees (i.e. the forests trees to be rendered) select the terrain, activate the tab _Particles_ in the _Properties_ window, find the panel _Emission_ and the field _Number_ (see the image below).

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/particles_number.png)