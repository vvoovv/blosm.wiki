This document provides illustrations for the code in building/roof/profile.py

An example roof profile for a gambrel roof shape is shown on the image below:

[![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/roof-profile/profile_definition.png)](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/roof-profile/profile_definition.svg)

And the resulting roof:

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/roof-profile/profile_roof_result.png)

Any valid roof profile must have the following properties:
* The profile is defined on the horintal axis _X_ between the coordinates _0.0_ and _1.0_. So the smallest X-coordinate must be _0.0_, the largest X-coordinate must be _1.0_.
* The largest coordinate on the vertical axis _Z_ must be _1.0_.

The X-axis of the roof profile coincides with the direction of the roof as defined by `self.direction`. The leftmost vertex of the building outline on the X-axis of the profile has X-coordinate _0.0_, the rightmost one has X-coordinate _1.0_ as shown on the image below:

[![](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/roof-profile/profile_slots.png)](https://raw.githubusercontent.com/wiki/vvoovv/blender-osm/images/roof-profile/profile_slots.svg)<br>
Image _Main_.

For each point of the profile an instance of the `Slot` class is created as shown on the image _Main_. The `Slot` class is used to form faces for the profiled roof. Each instance of the `Slot` class has a Python list `parts`. A _part_ is sequence of vertices that start at a slot and ends at the same slot or at a neighboring one. Y-coordinate of the first vertex of the _part_ in the coordinate system of the profile is stored for each _part_.

## Workflow
* Create an instance of the _building/roof/profile/RoofProfile_ class giving it a structure like _gabledRoof_, _roundRoof_, _gambrelRoof_ or _saltboxRoof_ from _building/roof/profile/RoofProfile_. The class will be used to process all buildings or building parts with the given shape.

For each building or building part with the given roof shape

* Call _RoofProfile.init(..)_:<br>
It calls in turn Roof.init(..). The latter methods creates an instance of _util/polygon/Polygon_ for the outline. The constructor of _Polygon_ class removes straight angles to calculate the default roof direction correctly

* Call _RoofProfile.make(..)_:<br>
Call _Roof.processDirection()_ to calculate the roof direction as a unit vector and projections of the outline vertices on the roof direction vector. Also find the index of outline vertices with the smallest projection and with the largest projection. The vertex with the smallest projection is the leftmost vertex along the roof direction vector. The vertex with the largest projection is the rightmost vertex along the roof direction vector. Also calculate the polygon width as the difference between the largest and the smallest projections.<br><br>

For the rest of code follow the detailed description in _RoofProfile.make(..)_ and in the classes _building/roof/profile/Slot_ and _building/roof/profile/ProfiledVert_.