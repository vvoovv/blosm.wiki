A Blender scene is called georeferenced if it has custom properties _lat_ and _lon_ and optionally _heading_ (rotation angle).

The _lat_ and _lon_ correspond to the the origin of the Blender global coordinate system.

Python module _transverse_mercator.py_ located in [blosm/util/transverse_mercator.py](https://github.com/vvoovv/blosm/blob/release/util/transverse_mercator.py) can be used to perform conversions between geographical coordinates and coordinates _x_ and _y_ in the Blender global coordinate system:

	import bpy
	from bl_ext.user_default.blosm.util.transverse_mercator import TransverseMercator
	
	scene = bpy.context.scene
	projection = TransverseMercator(lat=scene["lat"], lon=scene["lon"])
	
	# converting from the Blender global coordinate system to the geographical coordinates:
	(lat, lon) = projection.toGeographic(x, y)
	
	# converting from the geographical coordinates to the Blender global coordinate system:
	(x, y) = projection.fromGeographic(lat, lon)