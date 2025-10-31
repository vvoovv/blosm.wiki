This section describes import of 3D tiles from different provider besides Google. Import of Google 3D cities in the 3D Tiles format is described [here](Import-of-Google-3D-Cities).

## Introduction

Blosm supports importing 3D city models in the open 3D Tiles format widely used for streaming large-scale 3D environments. Some municipalities and regional authorities publish their own open 3D Tiles datasets. A curated list of publicly available 3D Tiles datasets can be found in the table [here](Data-sets-with-OGC-3D-Tiles). A URL from the last column _Root URL_ will be required for an import

## Warning
Please be extremely careful with importing large areas and using a smaller value of the parameter _Geometric error_ (see below). That may lead to
* A very long time to download and import of 3D Tiles for your area of interest
* A huge number of triangles in the resulting mesh.

That's why we recommend starting from a small area, say 1x1 km and the default value (_30_) of the parameter _Geometric error_.


