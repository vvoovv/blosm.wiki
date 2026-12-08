The [Pro documentation](Premium-Version) covers the additional features of [Blosm Pro](https://prochitecture.gumroad.com/l/blosm).

[![](images/blosm_main.png)](https://prochitecture.gumroad.com/l/blender-osm)

## Contents

* [Introduction](#introduction)
* [Video tutorial](#video-tutorial)
* [Installation](#installation)
* [Basic usage](#basic-usage)
* [Import of 3D Cities in 3D Tiles Format](#import-of-3d-cities-in-3d-tiles-format)
* [OpenStreetMap import from a database server](#openstreetmap-import-from-a-database-server)
* [OpenStreetMap import from regional extracts](#openstreetmap-import-from-regional-extracts)
* [OpenStreetMap import from a local file](#openstreetmap-import-from-a-local-file)
* [Terrain import](#terrain-import)
* [Image overlay import](#image-overlay-import)
* [GPX import](#gpx-import)
* [Import Settings](#import-settings)
* [Roads and Paths](#roads-and-paths)
* [Tips and Tricks](#tips-and-tricks)
* [Limitations](#limitations)
* [Links and Contacts](#links-and-contacts)

## Introduction

**Blosm**, formerly known as Blender-OSM, is an addon for Blender that imports Google 3D cities, OpenStreetMap data, and terrain from around the world in a few steps.

[Get the Base version](https://prochitecture.gumroad.com/l/blender-osm). Payment is optional and helps support development. The source code is available under the GPL.

Blosm can import:

* **Buildings.** Building height and floor-count tags determine the geometry. Complex buildings can be assembled from their tagged parts. Supported roof shapes include [[flat|Supported-Roof-Shapes#flat]], [[gabled|Supported-Roof-Shapes#gabled]], [[hipped|Supported-Roof-Shapes#hipped]] (quadrilateral outlines only), [[mono-pitched|Supported-Roof-Shapes#mono-pitched]], [[half-hipped|Supported-Roof-Shapes#half-hipped]], [[round|Supported-Roof-Shapes#round]], [[pyramidal|Supported-Roof-Shapes#pyramidal]], [[gambrel|Supported-Roof-Shapes#gambrel]], [[dome|Supported-Roof-Shapes#dome]], [[onion|Supported-Roof-Shapes#onion]], and [[saltbox|Supported-Roof-Shapes#saltbox]]. If terrain is selected, buildings are placed on it automatically.
* **Water.** Rivers and lakes are imported as polygons; coastlines are imported as edges. Water polygons can be projected onto terrain.
* **Vegetation areas.** Forests, grassland, and scrub are imported as polygons and can be projected onto terrain.
* **Roads, paths, and railways.** These are imported as curves with profile objects that define their width.
* **Terrain.** Blosm downloads real-world elevation data with global coverage and a resolution of approximately 30 metres. See [[Terrain]] for details.
* **GPX tracks.** Tracks are imported as curves and can be projected onto terrain.

Polygons with holes are supported.

## Video tutorial

Watch [Nicko16’s video tutorial](https://www.youtube.com/watch?v=Thx08Q4etVc). It was made for Pro, but most of the workflow also applies to Base. The video shows an older interface; use the current instructions below for installation and control names.

## Installation

Download the [Base version](https://prochitecture.gumroad.com/l/blender-osm). The addon is supplied as a ZIP named `blosm_<version>.zip`, for example `blosm_2.9.0.zip`. Do not unpack it. If your browser unpacks ZIP files automatically, disable that behaviour and download the archive again.

Blosm requires **Blender 4.5 or newer**. We recommend the latest stable version from [blender.org](https://www.blender.org/download/). The screenshots on this page were taken in Blender 5.3.

**Updates and upgrades:** install the new ZIP over the existing installation. You do not need to remove the previous version of Blosm, including when upgrading from Base to Pro.

<img src="images/installation_addons.png" alt="Blender 5.3 Add-ons tab and Install from Disk menu" width="800" />

1. Open **Edit → Preferences → Add-ons** ![](images/letters/e.png).
2. Open the drop-down menu ![](images/letters/b.png) in the upper-right corner and choose **Install from Disk...** ![](images/letters/d.png).
3. Select the downloaded Blosm ZIP and confirm the installation. Keep the ZIP compressed.
4. Search for **Blosm** ![](images/letters/a.png) in the Add-ons tab. Make sure its checkbox is enabled ![](images/letters/c.png), then expand the entry to show the addon preferences.

Blosm needs online access to download data. If Blender asks for permission, allow online access. You can also enable **Allow Online Access** under **Preferences → System → Network**.

<img src="images/base_preferences.png" alt="Blosm Base preferences in Blender 5.3" width="760" />

Set **Data directory for downloaded files** ![](images/letters/a.png) to an existing folder where Blosm can store OpenStreetMap, terrain, and imagery data. This setting is required for every OpenStreetMap import, including imports from local files. Use an absolute path; if the folder browser shows **Relative Path**, leave it unchecked.

Configure only the services you intend to use:

* **Google 3D Tiles:** enter your **Google 3D Tiles key** ![](images/letters/b.png), or use **Get it!** ![](images/letters/c.png) to open Google's setup instructions. See [Import of Google 3D Cities](Import-of-Google-3D-Cities#google-3d-tiles-key) for API setup and billing information.
* **Cesium ion:** EU/EEA users affected by Google's restriction can enter a **Cesium ion access token** ![](images/letters/d.png). The adjacent **Get it!** button ![](images/letters/e.png) opens the token page. Review the [Cesium ion instructions and conditions for free use](Import-of-Google-3D-Cities#cesium-ion-access-token) before choosing this access method.
* **ArcGIS imagery:** enter your **ArcGIS access token** ![](images/letters/f.png), or click **Get it!** ![](images/letters/g.png). Follow [Getting an ArcGIS access token](Getting-ArcGIS-access-token) for setup instructions.
* **Mapbox imagery and maps:** enter your **Mapbox access token** ![](images/letters/h.png), or click **Get it!** ![](images/letters/i.png). Follow [Getting a Mapbox access token](Getting-Mapbox-access-token) for setup instructions.

For a quick test, follow the [OpenStreetMap database import steps](#openstreetmap-import-from-a-database-server) below and import a small area.

## Basic usage

The addon panel is on the **Blosm** tab in the right sidebar of Blender's **3D Viewport**. Press `N` to show or hide the sidebar.

Start with a small area. For OpenStreetMap imports, keep **Progressive import** enabled to see objects appear as they are imported and to navigate the viewport between import steps. Progressive import is slower than importing with this option disabled. The panel displays progress and provides a **Cancel import** button while an import is running. Individual processing steps may briefly pause the viewport.

Choose the workflow you need:

* [Import of 3D Cities in 3D Tiles Format](#import-of-3d-cities-in-3d-tiles-format)
* [OpenStreetMap import from a database server](#openstreetmap-import-from-a-database-server)
* [OpenStreetMap import from regional extracts](#openstreetmap-import-from-regional-extracts)
* [OpenStreetMap import from a local file](#openstreetmap-import-from-a-local-file)
* [Terrain import](#terrain-import)
* [Image overlay import](#image-overlay-import)
* [GPX import](#gpx-import)

## Import of 3D Cities in 3D Tiles Format

Blosm imports 3D city models in the open **3D Tiles** format, which is designed for streaming large 3D environments. Google provides photorealistic 3D Tiles for many cities. Municipalities and regional authorities also publish their own datasets; see the [list of publicly available 3D Tiles datasets](Data-sets-with-OGC-3D-Tiles).

Follow the instructions for your data source:

* [Import of Google 3D Tiles](Import-of-Google-3D-Cities)
* [Import of 3D Tiles from other providers](Import-of-3D-Tiles)

## OpenStreetMap import from a database server

<img src="images/base_osm_server.png" alt="Blosm Base OpenStreetMap server-import controls in Blender 5.3" width="500" />

OpenStreetMap database servers are often overloaded. If an import attempt fails, Blosm will offer to retry using [regional extracts](#openstreetmap-import-from-regional-extracts) instead.

1. Set the data selector ![](images/letters/d.png) to **OpenStreetMap**.
2. Click **select** ![](images/letters/a.png) to open the map-extent selector in your browser. Select an area and follow the instructions on the page to copy its coordinates to the clipboard. Return to Blender.
3. Click **paste** ![](images/letters/b.png) to fill in the coordinates.
4. Keep **Progressive import** ![](images/letters/c.png) enabled for progressive loading and viewport navigation between import steps.
5. Under **Import from** ![](images/letters/f.png), choose **Database server**.
6. To place buildings and other objects on terrain, [import the terrain](#terrain-import) first. Blosm automatically selects the imported terrain in the **Terrain** field ![](images/letters/g.png). You can also select an existing mesh object there. Leave the field empty to place the imported objects at zero elevation.
7. Use the mode selector ![](images/letters/h.png) to choose **3D** or **2D**. The **3D** mode imports building geometry; **2D** imports flat geometry. See [Import Settings](#import-settings) for the other options.
8. Adjust the import settings if needed, then click **import** ![](images/letters/e.png).

Large scenes may extend beyond the viewport's far clipping distance. Increase **Clip End** in the 3D Viewport sidebar's **View** tab to at least 10,000 metres, or more for a larger area. Adjust the clipping distance of render cameras as needed.

## OpenStreetMap import from regional extracts

As an alternative to **Database server**, choose **Regional extracts** under **Import from** ![](images/letters/f.png). Blosm uses cached regional files or downloads missing files from geofabrik.de, then imports the selected area. This can take longer than using the database server, even when the regional files are already cached.

The import options are the same as for [OpenStreetMap import from a database server](#openstreetmap-import-from-a-database-server).

## OpenStreetMap import from a local file

<img src="images/base_osm_file.png" alt="Blosm Base local OSM-file import controls in Blender 5.3" width="500" />

1. Make sure **Data directory for downloaded files** is set in the [addon preferences](#installation). It is required even when importing a local file.
2. Set the data selector ![](images/letters/b.png) to **OpenStreetMap**, then choose **Local file** under **Import from** ![](images/letters/d.png).
3. Use the folder button in the **File** field ![](images/letters/e.png) to select an OSM XML (`.osm`) or OSM PBF (`.osm.pbf`) file.
4. To import the whole file, leave **Filter by coordinates** ![](images/letters/f.png) unchecked. To import only an area of the file, enable it, then use the extent controls that appear to select and paste the coordinates.
5. Keep **Progressive import** ![](images/letters/a.png) enabled for progressive loading and viewport navigation between import steps.
6. Set **Terrain** ![](images/letters/g.png) if needed and choose the geometry mode ![](images/letters/h.png).
7. Click **import** ![](images/letters/c.png).

Coordinate filtering keeps the complete geometry of features that intersect the selected area, including polygons with holes. It can only use geometry present in the file. Filtering a large file can take time and use temporary disk space. For an area crossing the date line, make two imports and use **Relative to initial import** to align them.

## Terrain import

<img src="images/terrain.png" alt="Blosm terrain import controls in Blender 5.3" width="500" />

1. Set the data selector ![](images/letters/c.png) to **terrain**.
2. Use **select** ![](images/letters/a.png) and **paste** ![](images/letters/b.png) to set the area, unless it is already set from a previous import.
3. Keep **Relative to initial import** ![](images/letters/e.png) enabled to align the terrain with earlier Blosm imports in the same scene.
4. Click **import** ![](images/letters/d.png). Blosm selects the imported terrain automatically for subsequent OpenStreetMap and image-overlay imports.

The **Advanced → Vertex reduction** settings let you reduce the terrain mesh density. Choose a lower **Ratio** ![](images/letters/f.png) if the full-resolution mesh is too large for your needs.

Increase the viewport's **Clip End** distance to at least 10,000 metres for a large area. You can edit the terrain in **Edit Mode** or **Sculpt Mode**; [Proportional Editing](https://docs.blender.org/manual/en/latest/editors/3dview/controls/proportional_editing.html) can help with mesh adjustments.

After importing terrain, switch the data selector back to **OpenStreetMap** to import buildings and other features, or choose **image overlay** to add imagery.

## Image overlay import

Blosm supports these image overlays:

* **ArcGIS Satellite:** satellite imagery from Esri; requires an ArcGIS access token.
* **Mapbox Satellite:** satellite imagery from Mapbox; requires a Mapbox access token.
* **OSM Mapnik:** the general-purpose map displayed at [openstreetmap.org](https://www.openstreetmap.org).
* **Mapbox Streets:** a map based on OpenStreetMap data; requires a Mapbox access token.
* **Custom URL:** a tile-URL template or Mapbox style URL; see [Custom URL](#custom-url).

<img src="images/overlay.png" alt="Blosm image-overlay import controls in Blender 5.3" width="500" />

1. Set the data selector ![](images/letters/c.png) to **image overlay**.
2. To project imagery onto existing terrain, select its mesh in **Terrain** ![](images/letters/e.png). Blosm selects this object automatically after a terrain import. To create a flat mesh instead, leave **Terrain** empty and set the area with **select** ![](images/letters/a.png) and **paste** ![](images/letters/b.png).
3. Choose an **Overlay** type ![](images/letters/f.png). For ArcGIS or Mapbox, first set the corresponding access token in the [addon preferences](#installation).
4. For **Custom URL**, enter the URL template in the field that appears below the overlay selector.
5. Keep **Set default material** ![](images/letters/g.png) enabled to apply a material containing the overlay image. If you disable it, the image is still available in Blender's Image Editor as **overlay.png**.
6. Enable **Save overlay to file** ![](images/letters/h.png) to save the stitched image in the data directory's `texture` folder. Otherwise, Blosm packs it into the Blender file.
7. Click **import** ![](images/letters/d.png).

Blosm reuses image tiles already stored in the data directory. To see the texture in the viewport, choose **Material Preview** or **Rendered** shading, as shown in the [viewport shading screenshot](images/viewport_shading.png).

### Custom URL

You can use either a tile-URL template containing `{x}`, `{y}`, and `{z}`, or a Mapbox style URL beginning with `mapbox://styles/`.

#### Tile-URL templates

Paste the template without replacing `{x}`, `{y}`, or `{z}`: Blosm fills in the horizontal tile coordinate, vertical tile coordinate, and zoom level. For example:

* `https://tile.openstreetmap.org/{z}/{x}/{y}.png` — the standard OpenStreetMap map.
* `http://mt.google.com/vt/lyrs=s&x={x}&y={y}&z={z}` — a Google satellite-imagery URL.
* `http://mt.google.com/vt/lyrs=m&x={x}&y={y}&z={z}` — a Google map URL.
* `http://mt.google.com/vt/lyrs=t&x={x}&y={y}&z={z}` — a Google terrain-map URL.

Check the provider's terms and usage limits before using a tile service. The Google URL examples above may conflict with Google's terms of use; use them at your own risk.

#### Mapbox style URLs

Create a style in [Mapbox Studio](https://studio.mapbox.com), then click **Share your style**:

![Share a Mapbox style](images/mapbox/mapbox_style_1.png)

Under **Developer resources**, copy the **Style URL**:

![Copy a Mapbox Style URL](images/mapbox/mapbox_style_2.png)

Paste it into Blosm's custom URL field. A Mapbox access token must also be set in the addon preferences.

### Export of terrain texture

If **Save overlay to file** was enabled during import, the image is already stored in the data directory's `texture` folder.

To save a packed image to disk instead:

1. Save your Blender file.
2. Choose **File → External Data → Unpack Resources**.
3. Choose an option that writes the image files to disk, such as **Write files to current directory (overwrite existing files)**.

The unpacked texture files are saved alongside the Blender file. You can also open **overlay.png** in the Image Editor and use **Image → Save As** to choose a destination.

## GPX import

Blosm imports GPX tracks as Blender curves. GPX routes and waypoints are not imported.

A typical workflow is to [import terrain](#terrain-import) first and optionally add an [image overlay](#image-overlay-import).

<img src="images/gpx.png" alt="Blosm GPX import controls in Blender 5.3" width="500" />

1. Set the data selector ![](images/letters/a.png) to **gpx**.
2. Use the **File** field ![](images/letters/c.png) to select a GPX track.
3. Select the terrain mesh in **Terrain** ![](images/letters/d.png), if needed. Blosm fills in this field automatically after a terrain import.
4. Enable **Project GPX-track on terrain** ![](images/letters/e.png) to place the track on the terrain and ignore the elevations in the GPX file. Disable it to use the file's elevation values.
5. Click **import** ![](images/letters/b.png).

## Import Settings

Blosm provides reasonable defaults. Adjust these settings to suit your data and scene.

<img src="images/osm_settings.png" alt="Base OpenStreetMap settings with Progressive import disabled in Blender 5.3" width="500" />

The screenshot shows the settings with **Progressive import** disabled so that **Import as a single object** is visible.

**Import from** ![](images/letters/a.png) determines whether OpenStreetMap data comes from a database server, regional extracts, or a local OSM XML/PBF file.

**Terrain** ![](images/letters/b.png) selects the mesh used to place imported objects on the terrain. Any suitable mesh can be used. Leave it empty to place objects at zero elevation. See [Terrain import](#terrain-import) to download elevation data.

**3D / 2D** ![](images/letters/c.png) selects the geometry mode. In **2D** mode, buildings are imported as flat polygons.

**Import buildings** ![](images/letters/d.png) enables building import. In **3D** mode, Blosm follows the OSM [Simple 3D Buildings](https://wiki.openstreetmap.org/wiki/Simple_3D_buildings) specification. Buildings are placed on the selected terrain, if any.

**Import water objects**, **Import forests**, **Import other vegetation**, **Import roads and paths**, and **Import railways** control the remaining feature categories. Where terrain is selected, flat layers are clipped to its extent and projected onto it. Blosm may create a mesh with an `_envelope` suffix for clipping and use Boolean and Shrinkwrap modifiers. If a projected surface is hidden by the terrain, adjust the Shrinkwrap modifier's **Offset**.

* **Import water objects** ![](images/letters/e.png): rivers and lakes become polygons; coastlines become edges. Create faces for seas and oceans from the imported coastline edges if needed.
* **Import forests** ![](images/letters/f.png): forest and woodland areas become polygons.
* **Import other vegetation** ![](images/letters/g.png): areas such as grassland, meadows, and scrub become polygons.
* **Import roads and paths** ![](images/letters/h.png) / **Import railways** ![](images/letters/i.png): features become curves with profile objects. See [Roads and Paths](#roads-and-paths) to adjust their width.

**Default roof shape** ![](images/letters/j.png) applies when a building has no roof-shape tag. The default is **flat**; **gabled** may be more appropriate for some villages.

**Level height** ![](images/letters/k.png) is the average floor height in metres. Blosm uses it when a building has a floor-count tag but no height tag, and varies the value around the average.

**Default number of levels** ![](images/letters/l.png) applies when neither a height nor a floor count is specified. Use `+` and `−` to add or remove entries and assign relative weights. For example, a weight of 40 for five levels and 10 for four levels makes five levels four times as likely as four levels.

### Import as a single object

**Import as a single object** ![](images/letters/m.png) is available when **Progressive import** is disabled. To control whether features are joined, first disable progressive import.

Blosm groups imported features into logical layers such as buildings, water, forests, vegetation, roads, and railways. These are Blosm categories, not Blender's old layer system.

When **Import as a single object** is enabled, features in a category are combined into one object:

![](images/import_osm_03.png)

When it is disabled, features are imported as separate objects and parented to an Empty representing the category. A complex building with several parts is still imported as one object in 3D mode; in 2D mode, only its outline is imported:

![](images/import_osm_04.png)

The OSM tags for each separate feature are stored as Blender custom properties:

![](images/import_osm_05.png)

When terrain is selected, flat layers are combined regardless of this setting. The setting still controls building objects.

**Relative to initial import** ![](images/letters/n.png) aligns the import with the first Blosm import in the scene. When disabled, the import is centred independently around Blender's origin.

**Setup script** ![](images/letters/o.png) lets advanced users select a Python setup script to customise the import. Leave the field empty to use the default workflow.

## Roads and Paths

Roads and paths are imported as curves with profile objects. Railways use the same approach.

The profiles are stored in the **way_profiles** collection. To change the width or cross-section of a road type:

1. Select the road curve and open its **Curve Data Properties**.
2. Under **Geometry → Bevel → Object**, find the assigned profile:

![](images/bevel_object_for_roads.png)

3. Make the **way_profiles** collection visible and enable the corresponding profile object. The profiles are located near the scene origin.
4. Select the profile and press `Tab` to enter **Edit Mode**.
5. Scale or move its control points. Curves using that profile update automatically.
6. Press `Tab` to leave Edit Mode.

To convert a curve to a mesh, select it, right-click, and choose **Convert To → Mesh**.

## Tips and Tricks

* Increase the 3D Viewport's **Clip End** distance and the far clipping distance of render cameras for large scenes. Start with at least 10,000 metres and increase it as needed.
* Large OSM files can take substantial time and memory to import. Start with a small area, or use **Filter by coordinates** when importing a local file. Progressive import improves feedback but does not remove the memory cost of a large scene.
* If OSM does not specify wall and roof colours or materials, Blosm uses the default **wall** and **roof** materials:

![](images/import_osm_02.png)

You can edit these materials or replace them with your own.

### Custom map projections

The old **bpyproj** integration applies to legacy Blender 2.8x installations. It is not supported by the current Blosm release, which requires Blender 4.5 or newer. See the [bpyproj documentation](https://github.com/prochitecture/bpyproj) and the [dependency discussion](https://github.com/JeremyBYU/bpyproj/issues/18#issuecomment-1099333797) for details.

## Limitations

* Hipped roofs require quadrilateral building outlines.
* Base uses simple, untextured materials. For tileable building textures and lit windows, see [Blosm Pro](Premium-Version).

## Links and Contacts

* [Blosm Base](https://prochitecture.gumroad.com/l/blender-osm)
* Email: [prokitektura+support@gmail.com](mailto:prokitektura+support@gmail.com)
* Facebook: [@prochitecture](https://www.facebook.com/prochitecture)
* X / Twitter: [@prochitecture](https://twitter.com/prochitecture)
* [Blender Artists discussion](https://blenderartists.org/forum/showthread.php?334508-Addon-blender-osm-OpenStreetMap-and-terrain-for-Blender) — ask questions, share renders, and discuss your experience with Blosm.
* [Issues and feature requests](https://github.com/vvoovv/blosm/issues)
