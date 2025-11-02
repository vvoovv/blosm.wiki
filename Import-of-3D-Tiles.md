<img width="884" height="603" alt="image" src="https://github.com/user-attachments/assets/70dee68c-0273-43bc-bea0-27ad387fc9f3" />

This section describes import of 3D tiles from different provider besides Google. Import of Google 3D cities in the 3D Tiles format is described [here](Import-of-Google-3D-Cities).

## Introduction

Blosm supports importing 3D city models in the open 3D Tiles format widely used for streaming large-scale 3D environments. Some municipalities and regional authorities publish their own open 3D Tiles datasets. A curated list of publicly available 3D Tiles datasets can be found in the table [here](Data-sets-with-OGC-3D-Tiles). A URL from the last column _Root URL_ will be required for an import.

## Warning
Please be extremely careful with importing large areas and using a smaller value of the parameter _Geometric error_ (see below). That may lead to
* A very long time to download and import of 3D Tiles for your area of interest
* A huge number of triangles in the resulting mesh.

That's why we recommend starting from a small area, say 1x1 km and the default value (_30_) of the parameter _Geometric error_.

## Basic Usage
<img alt="image" src="https://github.com/user-attachments/assets/78f34e74-2e06-43c3-b381-d8d70a8cecbd" />

* The addon panel is located on the `Blosm` tab of the right side panel of the Blender _3D View_. The panel is toggled with the `N` key.
* Set the value of the drop-down list ![](images/letters/d.png) to _3D Tiles_.
* Set the property _Source_ ![](images/letters/e.png) to _Custom_.
* Press the button _select_ ![](images/letters/a.png) to select a map extent for your area of interest. A browser window pops up with the special page to select the map extent. Follow the instructions on the webpage. Note that the selected area must be within the border of the data set specified in the later step via the root URL. At the end of this step you will have a string with coordinates copied to the clipboard. Now return back to Blender.
* Press the button _paste_ ![](images/letters/b.png) to paste the coordinates of your area of interest.
* Paste a root URL to the field ![](images/letters/f.png). The root URL is provided in the last column _Root URL_ of the [table](Data-sets-with-OGC-3D-Tiles) with publicly available 3D Tiles datasets.
* Select a desired level of details by setting the parameter _Geometric error_ ![](images/letters/f.png) after reading the [warning](#warning) above. The smaller the geometric error, the more detailed the imported scene will be. Start with the default value (_30_) of this parameter, then try dividing the current value of the geometric error by two to get a more detailed scene. Unfortunately it isn't possible to simplify this setting since different 3D Tiles data sets use different scale of the geometric error.
* Set the option _Viewport Shading_ to _Material Preview_ or _Rendered_ to see a textured scene. The option is normally located at the top of the Blender 3D View as shown on the [screenshot](images/viewport_shading.png).
* Press the button _import_ ![](images/letters/d.png) to start download and import of 3D Tiles.
* Enjoy the imported photorealistic scene!


