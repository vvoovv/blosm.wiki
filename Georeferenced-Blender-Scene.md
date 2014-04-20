A Blender scene is called georeferenced if it has custom properties _latitude_ and _longitude_ and optionally _heading_ (rotation angle).

![](https://raw.githubusercontent.com/wiki/vvoovv/blender-geo/images/georeferencing_03.png)

The _latitude_ and _longitude_ correspond to the the origin of the Blender global coordinate system.

Python module [transverse_mercator](https://github.com/vvoovv/blender-geo/blob/master/transverse_mercator.py) can be used to perform conversions between geographical coordinates and coordinates _x_ and _y_ in the Blender global coordinate system:

	from transverse_mercator import TransverseMercator
	
	scene = bpy.context.scene
	projection = TransverseMercator(lat=scene["latitude"], lon=scene["longitude"])
	
	# converting from the Blender global coordinate system to the geographical coordinates:
	(lat, lan) = projection.toGeographic(x, y)
	
	# converting from the geographical coordinates to the Blender global coordinate system:
	(x, y) = projection.fromGeographic(lat, lon)