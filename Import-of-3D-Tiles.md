<img width="884" height="603" alt="image" src="https://github.com/user-attachments/assets/70dee68c-0273-43bc-bea0-27ad387fc9f3" />

This section describes how to import 3D Tiles from providers other than Google.  
The import process for **Google 3D Cities** in the 3D Tiles format is described [here](Import-of-Google-3D-Cities).

* [Introduction](#introduction)
* [Warning](#warning)
* [Basic Usage](#basic-usage)
* [Import Settings](#import-settings)
* [Export and Custom Materials](#export-and-custom-materials)
* [Baking into a Single Texture (only in the Pro version)](#baking-into-a-single-texture-only-in-the-pro-version)

## Introduction
Blosm supports importing 3D city models in the open 3D Tiles format, which is widely used for streaming large-scale 3D environments. Some municipalities and regional authorities publish their own open 3D Tiles datasets. A curated list of publicly available 3D Tiles datasets can be found in the table [here](Data-sets-with-OGC-3D-Tiles). You’ll need a URL from the last column (_Root URL_) to perform an import.

## Warning
Please be cautious when importing large areas or using a small value for the _Geometric error_ parameter (see below). Doing so may result in:
* Extremely long download and import times for your selected area.
* An excessively large number of triangles in the resulting mesh.

For best results, start with a small area (for example, 1×1 km) and the default value (_30_) of the parameter _Geometric error_.


## Basic Usage
<img alt="image" src="https://github.com/user-attachments/assets/78f34e74-2e06-43c3-b381-d8d70a8cecbd" />

* The addon panel is located under the _Blosm_ tab in the right-side panel of Blender’s _3D View_. You can toggle it using the `N` key.
* Set the value of the drop-down list ![](images/letters/d.png) to _3D Tiles_.
* Set the _Source_ property ![](images/letters/e.png) to _Custom_.
* Press the _select_ button ![](images/letters/a.png) to choose the map extent for your area of interest. A browser window will open with a special map page. Follow the on-screen instructions. Ensure that the selected area lies within the boundaries of the data set specified later via the root URL. At the end of this step, a string of coordinates will be copied to your clipboard. Return to Blender.
* Press the _paste_ button ![](images/letters/b.png) to paste your selected area coordinates.
* Paste the root URL into the field ![](images/letters/f.png). The root URL is listed in the last column (_Root URL_) of the dataset [table](Data-sets-with-OGC-3D-Tiles).
* Adjust the desired level of detail using the _Geometric error_ parameter ![](images/letters/g.png). Read the [warning](#warning) above first. The smaller the geometric error, the more detailed the imported scene will be. Start with the default value (_30_), then try halving it for higher detail. Note that different 3D Tiles datasets use different geometric error scales, so some experimentation may be needed.
* Set _Viewport Shading_ to _Material Preview_ or _Rendered_ to view textured scenes. This option is located at the top of Blender’s 3D View, as shown in the [screenshot](images/viewport_shading.png).
* Press the _import_ button ![](images/letters/d.png) to start downloading and importing the 3D Tiles.
* Enjoy your imported photorealistic scene!


## Import Settings

**Join 3D Tiles objects** ![](images/letters/h.png)<br/>
If enabled, all imported 3D Tiles are merged into a single Blender object, and duplicate vertices are removed. If disabled, each 3D Tile remains a separate Blender object.

**Relative to initial import** ![](images/letters/i.png)<br/>
If enabled, the current import is positioned relative to the first import performed with Blosm (rather than Blender’s world origin). If disabled, previous imports are ignored, and the new import is positioned relative to Blender’s zero point.


## Export and Custom Materials

Important note. It is strongly recommended to use the latest version of Blender. There seemed to be a bug with the texture unpacking in the previous versions of Blender (before the version 4.3.2).

![](images/tools_replace_materials_export_ready.png)

Materials applied to imported Google 3D Tiles can't be exported. You can automatically replace those materials with export-ready ones. Select Blender objects in question with Google 3D Tiles. The section _Tools_ appears at the bottom of the _3D Tiles_ panel. Simply press the button _Replace Materials_ to get export-ready materials for the selected objects.

Two additional steps are required for an export. First, save you Blender file with the imported Google 3D Tiles. Second, unpack all texture images: _Main menu_ -> _File_ -> _External Data_ -> _Unpack Resources_. In the popup-window select _Use files in current directory (create when necessary)_:

![](images/blender_unpack_all_options.png)

The texture images will be written to the folder _textures_ next to your Blender file. Finally, perform an export to a file next to your Blender file.

It is also possible to replace materials in the selected objects with custom ones. Select the option _custom_ in the _Tools_ panel, select your custom material in the _Material_ field and press the button _Replace Materials_.

![](images/tools_replace_materials_custom.png)

Your custom material should have an _Image Texture_ node with the label _BASE COLOR_ (case-sensitive!). In that case the image texture from the original material will be set to that _Image Texture_ node in your custom material.

![](images/tools_replace_materials_base_color.png)

## Baking into a Single Texture (only in the Pro version)

<img src="https://github.com/user-attachments/assets/df8ef52d-0670-4704-84ab-83ced48fe83a" />

A typical 3D Tiles import creates many separate textures. Blosm provides a convenient one-click feature to bake all these textures into a single image. This functionality is available only in the [Pro version](https://prochitecture.gumroad.com/l/blosm).

Because baking can take some time, it’s recommended to perform it in a separate instance of Blender.

Select one or more Blender objects created during the 3D Tiles import. The baking options will appear in the Tools section at the bottom of the 3D Tiles panel.

<img alt="image" src="https://github.com/user-attachments/assets/4ed8edcd-9535-4158-b416-9793a2adf291" />

Set the desired texture size.

Keep the option “Replace active” disabled if you don’t want to replace the currently active Blender object with the baked result.

Click the _Bake_ button.
Depending on your scene complexity and the chosen texture size, the process may take a while. A confirmation message will appear once baking is complete.

The baked texture is stored directly in your Blender file.

No additional steps are needed when exporting to glTF.

However, for exports to FBX or OBJ formats, the baked texture image must be saved to disk:
* Save your Blender file that contains the imported 3D Tiles.
* Open the _Image Editor_ in Blender.
* In the top bar, find the baked texture in the image list. Its name starts with the active object’s name and ends with either _Bake Emit_ or _Bake Diffuse_. For example, if the active object is named _3D Tiles_, the baked image will be named _3D Tiles Bake Emit_ or _3D Tiles Bake Diffuse_.
* Press `Shift` + `Alt` + `S` to open the save dialog. Make sure _Relative Path_ is checked, then save the image next to your Blender file.

After that, your Blender object with the baked texture can be safely exported. It’s recommended to export it next to your Blender file and the baked texture file.


