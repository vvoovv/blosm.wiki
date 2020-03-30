![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/custom_textures_rendering.png)

## Introduction
This page describes how to use custom textures (e.g. from textures.com) with the **blender-osm (premium)** addon.

It is assumed that you have installed the addon and read the [[documentation | Premium Version#installation]], in particular how the addon assigns Blender materials to imported buildings (see the section [[Setup script and Blender file with materials | Premium Version#setup-script-and-blender-file-with-materials]]).

The addon supports creation of 3 types of Blender materials out of provided textures.

* _facades with window overlays_: A material contains two layers of textures. The lower texture layer is a seamless texture representing wall cladding (brick or plaster). The upper texture layer is a trasparent texture with windows, balconies and some facade decorations placed above the lower texture representing the wall cladding. The final diffuse color of the wall cladding is influenced by the color assigned by the addon to the vertices that constitute the facade in question. If the wall color is set for a building in OpenStreetMap, then it is assigned to the vertices of the building. Otherwise, a color from the list of predefined colors given in the setup script is assigned to the vertices of the building. The default groups of materials _commercial_, _residential_ and _neoclassical_ supplied in the Blender file _assets/building_materials.blend_ belong to this type.

* _seamless facades_: Seamless facade textures with windows, balconies and facade decorations. Such textures can be found at textures.com. The default group of materals _glass_ (for glassy buildings) supplied in the Blender file _assets/building_materials.blend_ belongs to this type.

* _seamless cladding_: Seamless cladding textures for walls and roofs. Such textures can be found at textures.com. The default groups of materials _brick_, _plaster_, _concrete_, _metal_, _gravel_ and <i>roof_tiles</i> supplied in the Blender file _assets/building_materials.blend_ belong to this type. Note, that for a Blender material with the name like <i>brick_color.N</i> (the word _color_ in the name ending), the final diffuse color of the wall or roof cladding is influenced by the color assigned by the addon to the vertices that constitute the face in question. For a Blender material with the name like _brick.N_ (no word _color_ in the name) the final diffuse color of the wall or roof cladding is determined by the corresponding diffuse texture only.

All Blender materials are created out of material templates and provided textures. The material templates can be found in the Blender file _assets/building_materials.blend_. The templates have the ending _template_ in their names, e.g. <i>facade_seamless_template</i>, <i>facade_seamless_ground_level_template</i>, <i>facade_seamless_emission_template</i>, <i>facade_seamless_ground_level_emission_template</i>. The addon creates a copy of the template material, sets paths to textures in the related Cycles nodes and sets some numerical parameters in some Cycles nodes. The parameters are needed to position the textures correctly.


## GUI to create materials
![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/tool_shelf_material_utilities.png)

* Open the Blender file _assets/building_materials.blend_.
* The GUI to create Blender materials is located in the Blender _Node Editor_. You can switch between different Blender editors through the button ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/f.png). In particular, the GUI is located on the `osm` tab of the left side panel of the _Node Editor_. The panel is also known as _Tool shelf_ and toggled with the `T` key.
* The type of Blender materials to create is set in the field ![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/a.png).


## Seamless facades
Follow the example below to understand how materials of the type _seamless facades_ are created.

* Create a separate directory on your hard drive for textures representing facades of _residential_ buildings. Download some or all textures listed [[here | Textures for residential buildings]]. Save the textures to that directory.
* Create a separate directory on your hard drive for textures representing facades of _commercial_ buildings. Download some or all textures listed [[here | Textures for commercial buildings]]. Save the textures to that directory.
* Optional. If you need Blender materials with windows emitting light for a late evening setting, create emission masks for the downloaded textures similar to the ones in the directories _assets/textures/facades/residential_ and _assets/textures/facades/commercial_. The white color corresponds to a bright lamp in a window. Place the emission mask next to the corresponding diffuse texture. The file name of each emission mask is composed of the file name of the related diffuse texture and the ending _emissive_. The file extension must be _png_. For example, if the file name of the diffuse texture is <i>TexturesCom_BuildingsHighRise0522_1_seamless_S.jpg</i>, then the corresponding file name of the emission mask must be <i>TexturesCom_BuildingsHighRise0522_1_seamless_S_emissive.png</i>.
* Open the Blender file _assets/building_materials.blend_.
* Set the value of the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/a.png)](#gui-to-create-materials) to _seamless facades_.
* Set the value of the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/b.png)](#gui-to-create-materials) to _residential_, since we are going to create Blender materials for residential buildings.
* Press the button _Delete materials..._ [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/e.png)](#gui-to-create-materials) to delete existing Blender materials for residential buildings in the currently opened Blender file.
* Select a Blender text block with texture attributes in the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/c.png)](#gui-to-create-materials). In our example the Blender text block with the texture attributes for residential buildings already exists and has the name <i>custom_textures_com_residential</i>. The attributes are comma separated. There is no comma at the end of a line. You should create a similar Blender text block for textures not used in the example. Each line in the text block contains the attributes for a specific texture:
    * the file name of the diffuse texture
    * the number of tiles along the horizontal axis (U-axis)
    * the number of tiles along the vertical axis (V-axis)
    * the default tile size in meters along horizontal axis (U-axis)
* Press the button _Create materials..._ [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/d.png)](#gui-to-create-materials) to generate materials. A file dialog will show up. Find the directory with the textures for residential buildings and select desired textures. Important: only diffuse textures must be selected! No emissive mask (if you have some) must be selected! Finally, press the button _Create materials..._ in the file dialog.
* For each selected diffuse texture, Blender materials with the names <i>residential.N</i> and <i>residential_ground_level.N</i> (_N_ is some number) will be created. If the diffuse texture has an emission mask next to it with the file name as specified above, additional Blender materials with the names <i>residential_emission.N</i> and <i>residential_ground_level_emission.N</i> will be created.
* Check, if the Blender Console (_Window → Toggle System Console_) has problem reports. The Blender Console is available only on Windows. You should start the addon from the command line on the other operatins systems to see messages printed to the console.
* Use the button [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/g.png)](#gui-to-create-materials) to find a specific Blender material and open it the Node Editor.
* Now repeat the same steps for textures representing facades of commercial buildings.
* Set the value of the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/b.png)](#gui-to-create-materials) to _commercial_, since we are going to create Blender materials for commercial buildings.
* Press the button _Delete materials..._ [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/e.png)](#gui-to-create-materials) to delete existing Blender materials for commercial buildings in the currently opened Blender file.
* Select a Blender text block with texture attributes in the field [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/c.png)](#gui-to-create-materials). In our example the Blender text block with the texture attributes for commercial buildings already exists and has the name <i>custom_textures_com_commercial</i>.
* Press the button _Create materials..._ [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/d.png)](#gui-to-create-materials) to generate materials. A file dialog will show up. Find the directory with the textures for commercial buildings and select desired textures. Important: only diffuse textures must be selected! No emissive mask (if you have some) must be selected! Finally, press the button _Create materials..._ in the file dialog.
* For each selected diffuse texture, Blender materials with the names <i>commercial.N</i> and <i>commercial_ground_level.N</i> (_N_ is some number) will be created. If the diffuse texture has an emission mask next to it with the file name as specified above, additional Blender materials with the names <i>commercial_emission.N</i> and <i>commercial_ground_level_emission.N</i> will be created.
* Check, if the Blender Console (_Window → Toggle System Console_) has problem reports.
* Use the button [![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/letters/g.png)](#gui-to-create-materials) to find a specific Blender material and open it the Node Editor.
* Save the currently opened Blender file and use it to import textured buildings from OpenStreetMap as decribed in the [[documentation | Premium Version#openstreetmap-import-from-the-server]].
* Using the textures from the example and OpenStreetMap data for Manhattan (New York City), one could get a render like on the header [image](#).