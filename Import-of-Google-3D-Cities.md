![](images/google_3d_tiles/main.png)

* [Introduction](#introduction)
* [Google 3D Tiles Key](#google-3d-tiles-key)
* [Cesium ion Access Token](#cesium-ion-access-token)
* [Warning](#warning)
* [Basic Usage](#basic-usage)
* [Import Settings](#import-settings)
* [Export and Custom Materials](#export-and-custom-materials)
* [Baking into a Single Texture (only in the Pro version)](#baking-into-a-single-texture-only-in-the-pro-version)
* [FAQ](#faq)

## Introduction

**Note for EU/EEA users**: Google 3D Tiles are [unavailable](https://developers.google.com/maps/comms/eea/map-tiles) for new projects created after July 8, 2025 with an EU/EEA billing address. Affected users can access Google 3D Tiles via Cesium ion instead: set the `Access via` option to `Cesium ion` and enter a Cesium ion access token in the Blosm preferences. More information can be found in the section [Cesium ion Access Token](#cesium-ion-access-token).

Import of Google's photorealistic 3D cities was made possible after the experimental [release](https://cloud.google.com/blog/products/maps-platform/create-immersive-3d-map-experiences-photorealistic-3d-tiles) of Photorealistic 3D Tiles by Google via public 3D Tiles API. Photorealistic 3D Tiles are a seamless 3D mesh textured with high resolution imagery. The term _Google 3D Tiles_ will be used below in this documentation page. Google 3D Tiles can be used to visualize over 2500 cities across 49 countries. The list of countries with 3D data (buildings, trees) can be found [here](https://developers.google.com/maps/coverage#countryregion-coverage-for-core-mapping-features). To see the exact borders of the areas with 3D data, open [Google Earth](https://earth.google.com) in your browser, toggle the list of layers by pressing the button _Layers_ and activate the layer _3D coverage_ in the list of layers.

By using Google 3D Tiles you are bound by
* [Google’s Terms of Service](http://www.google.com/intl/en/policies/terms)
* [Google Maps Platform Terms of Service](https://cloud.google.com/maps-platform/terms)
* [Google Privacy Policy](http://www.google.com/policies/privacy)

Also review:
* [Map Tiles API Policies](https://developers.google.com/maps/documentation/tile/policies)
* Google Maps Platform: [Commonly asked questions about our recently launched Photorealistic 3D Tiles](https://cloud.google.com/blog/products/maps-platform/commonly-asked-questions-about-our-recently-launched-photorealistic-3d-tiles)

## Google 3D Tiles Key
For using Google 3D Tiles you need a 3D Tiles Key. A valid bank card number is needed to setup a billing account required to get the 3D Tiles Key. However each month you will get [1000](https://developers.google.com/maps/billing-and-pricing/pricing#maps-3d-tiles-pricing) imports of Google 3D Tiles for free from Google Maps Platform. Google's detailed instruction on getting the 3D Tiles Key can be found [here](https://developers.google.com/maps/documentation/tile/get-api-key).

Don't forget to enable the Maps Tiles API as described [here](https://developers.google.com/maps/documentation/tile/cloud-setup#enabling-apis). Also, you shouldn't apply any restrictions to your 3D Tiles Key.

Once you got the 3D Tiles Key, enter it in the field _3D Tiles Key_ in the addon preferences.

## Cesium ion Access Token

Accessing Google 3D Tiles via Cesium ion is recommended only for EU/EEA users affected by the [Google restriction described above](#introduction). Other users can keep the `Access via` option set to the default value `Google` and use a [Google 3D Tiles Key](#google-3d-tiles-key).

To access Google 3D Tiles via Cesium ion, you need a [Cesium ion account](https://ion.cesium.com/signup/) and an access token. The free Community plan includes 1,000 root tiles per month for Google Photorealistic 3D Tiles. Free use is subject to eligibility conditions and usage limits. Before using the free plan, carefully review Cesium's [pricing FAQ](https://cesium.com/platform/cesium-ion/pricing/), especially the question _When do I need a paid account with a commercial license?_, to check whether your project qualifies or requires a paid account.

_Google Photorealistic 3D Tiles_ is listed in [My Assets](https://ion.cesium.com/assets) in your Cesium ion account by default.

Open the [Access Tokens](https://ion.cesium.com/tokens) page and create a token, keeping all default options unchanged. The required `assets:read` permission is enabled by default. Cesium's detailed instructions for creating and managing access tokens can be found [here](https://cesium.com/learn/ion/cesium-ion-access-tokens/).

Copy the token into the field `Cesium ion access token` in the Blosm addon preferences. In the _3D Tiles_ panel, set `Source` to `Google` and `Access via` to `Cesium ion`. Refer to the [Basic Usage](#basic-usage) for more detailed usage instructions.

## Warning
Please be extremely careful with importing large areas and using higher levels of details set in the drop-down list ![](images/letters/h.png) in the image [below](#basic-usage). That may lead to
* A very long time to download and import Google 3D Tiles for your area of interest
* Exceeding your quote at Google Cloud
* A huge number of triangles in the resulting mesh. For example, the central part of Amsterdam with the size 2.3x1.5 km imported with the level of details _building with details_ contains more then 2.5 million triangles. It is composed of more than 500 3D Tiles which takes a considerable time to download and import.

That's why we recommend starting from a small area, say 1x1 km and the level of details set to _groups of buildings_ or _separate buildings_.

Note that the lowest level of details is _whole city_ and the highest one is _buildings with more details_.

## Basic Usage
<img alt="Blosm 3D Tiles import controls labelled a to j" src="images/google_3d_tiles/basic_usage.png" width="380" />

* The addon panel is located on the `Blosm` tab of the right side panel of the Blender _3D View_. The panel is toggled with the `N` key.
* Set the value of the drop-down list ![](images/letters/d.png) to `3D Tiles`.
* Press the button `select` ![](images/letters/a.png) to select a map extent for your area of interest. A browser window pops up with the special page to select the map extent. Follow the instructions on the webpage. At the end of this step you will have a string with coordinates copied to the clipboard. Now return back to Blender.
* Press the button `paste` ![](images/letters/b.png) to paste the coordinates of your area of interest.
* Keep `Progressive import` ![](images/letters/c.png) enabled to see the imported 3D Tiles appear progressively while continuing to navigate the viewport.
* Ensure that the property `Source` is set to `Google` ![](images/letters/f.png).
* Keep `Access via` ![](images/letters/g.png) set to `Google`. EU/EEA users affected by the [Google restriction](#introduction) can select `Cesium ion` after setting a [Cesium ion access token](#cesium-ion-access-token) in the Blosm preferences.
* Select a desired level of details in the drop-down list ![](images/letters/h.png) after reading the [warning](#warning) above.
* Set the option `Viewport Shading` to `Material Preview` or `Rendered` to see a textured scene. The option is normally located at the top of the Blender 3D View as shown on the [screenshot](images/viewport_shading.png).
* Press the button `import` ![](images/letters/e.png) to start download and import of Google 3D Tiles.
* Enjoy the imported photorealistic scene!

## Import Settings

**Join 3D Tiles objects when finished** ![](images/letters/i.png)<br/>
If checked, the imported 3D Tiles will be merged into a single Blender object, double vertices will be deleted. Otherwise each 3D Tile will be preserved as as a separate Blender object.

**Relative to initial import** ![](images/letters/j.png)<br/>
If checked, the current import will be made relative to the initial one instead of Blender's zero point, provided that there were previous imports with the Blosm addon. If unchecked, the previous imports will be ignored and the current import will be made relative to Blender's zero point.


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


## FAQ
**Q**: I am getting the error _Unable to process the root URI of the 3D Tiles: HTTP Error 403: Forbidden_. How to fix it?<br>
**A**: Most likely you forgot to enable the Maps Tiles API as described [here](https://developers.google.com/maps/documentation/tile/cloud-setup#enabling-apis).

**Q**: I am getting the error _Unable to process the root URI of the 3D Tiles: HTTP Error 404: Not Found_. How to fix it?<br>
**A**: That kind of error occurs if something is wrong with your billing account at Google Cloud (e.g. invalid bank card). Please verify that everything was entered correctly in your billing account. See also [here](https://github.com/vvoovv/blosm/issues/363) and [here](https://github.com/vvoovv/blosm/issues/380).