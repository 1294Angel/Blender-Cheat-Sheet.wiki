<b>Core Data Access (bpy.data & bpy.context)</b><br>
<i style="font-size: smaller;">Access objects, datablocks, and scene data in Blender.</i><br><br>

# Objects<br>
bpy.data.objects &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">All objects in the file</i><br>
bpy.data.objects.new(name, object_data=None) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create new object</i><br>
bpy.data.objects.remove(obj) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Remove object</i><br><br>

# Meshes & Armatures<br>
bpy.data.meshes &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">All mesh datablocks</i><br>
bpy.data.meshes.new(name) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create new mesh</i><br>
bpy.data.armatures &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">All armature datablocks</i><br>
bpy.data.armatures.new(name) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create new armature</i><br><br>

# Materials<br>
bpy.data.materials &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">All materials</i><br>
bpy.data.materials.new(name) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create new material</i><br><br>

# Textures & Images<br>
bpy.data.textures &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">All textures</i><br>
bpy.data.images &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">All images</i><br>
bpy.data.images.load(filepath) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Load image from disk</i><br>
bpy.data.images.new(name, width, height) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create new image</i><br><br>

# Scenes<br>
bpy.data.scenes &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">All scenes</i><br>
bpy.data.scenes.new(name) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create new scene</i><br>
bpy.data.scenes.remove(scene) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Remove a scene</i><br><br>

# Cameras & Lights<br>
bpy.data.cameras &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">All cameras</i><br>
bpy.data.lights &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">All lights</i><br><br>

# Collections<br>
bpy.data.collections &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">All collections</i><br>
bpy.data.collections.new(name) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create new collection</i><br><br>

# Current context<br>
bpy.context.object &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Active object</i><br>
bpy.context.selected_objects &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Selected objects</i><br>
bpy.context.scene &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Current scene</i><br>
bpy.context.collection &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Active collection</i><br>
bpy.context.view_layer &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Active view layer</i><br>
bpy.context.mode &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Current mode ('OBJECT', 'EDIT', etc.)</i><br>
bpy.context.space_data &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Contextual space info (e.g., 3D view)</i><br>
bpy.context.area &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Current area (info, 3D view, etc.)</i><br>
bpy.context.region &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Region of current area</i><br>
bpy.context.region_data &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Region-specific data (like 3D view camera)</i><br>
bpy.context.window &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Current window</i><br>
bpy.context.window_manager &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Window manager</i><br><br>

# Example usage<br>
for obj in bpy.data.objects:<br>
&nbsp;&nbsp;&nbsp;&nbsp;print(obj.name, obj.type)<br>
for img in bpy.data.images:<br>
&nbsp;&nbsp;&nbsp;&nbsp;print(img.name, img.size)<br>
