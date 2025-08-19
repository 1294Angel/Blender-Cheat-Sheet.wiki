<b>⚡ Operators (bpy.ops)</b><br>
<i style="font-size: smaller;">Common operations in Blender.</i><br><br>

# Object Mode<br>
bpy.ops.object.mode_set(mode='EDIT') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Switch object mode (OBJECT, EDIT, POSE, etc.)</i><br>
bpy.ops.object.select_all(action='SELECT') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Select all objects</i><br>
bpy.ops.object.select_all(action='DESELECT') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Deselect all objects</i><br>
bpy.ops.object.duplicate() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Duplicate selected objects</i><br>
bpy.ops.object.delete() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Delete selected objects</i><br>
bpy.ops.object.join() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Join selected objects into one</i><br>
bpy.ops.object.origin_set(type='ORIGIN_CENTER_OF_MASS') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Set origin of object</i><br>
bpy.ops.object.shade_smooth() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Smooth shading</i><br>
bpy.ops.object.shade_flat() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Flat shading</i><br>
bpy.ops.object.convert(target='MESH') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Convert object type</i><br><br>

# Mesh Primitives<br>
bpy.ops.mesh.primitive_cube_add() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a cube</i><br>
bpy.ops.mesh.primitive_uv_sphere_add() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a UV sphere</i><br>
bpy.ops.mesh.primitive_cylinder_add() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a cylinder</i><br>
bpy.ops.mesh.primitive_plane_add() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a plane</i><br>
bpy.ops.mesh.primitive_cone_add() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a cone</i><br><br>

# Mesh Editing<br>
bpy.ops.mesh.subdivide(number_cuts=1) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Subdivide selected faces</i><br>
bpy.ops.mesh.extrude_region_move() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Extrude selected geometry</i><br><br>

# Transforms<br>
bpy.ops.transform.translate(value=(1,0,0)) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Translate object</i><br>
bpy.ops.transform.rotate(value=1.5708, orient_axis='Z') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Rotate object</i><br>
bpy.ops.transform.resize(value=(2,2,2)) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Scale object</i><br><br>

# View / Camera<br>
bpy.ops.view3d.camera_to_view_selected() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Align camera to selected</i><br>
bpy.ops.view3d.view_all(center=True) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Frame all objects</i><br><br>

# Parenting & Constraints<br>
bpy.ops.object.parent_set(type='OBJECT', keep_transform=True) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Parent objects</i><br>
bpy.ops.object.track_set(type='TRACKTO') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Track object to another</i><br>
bpy.ops.object.constraint_add(type='FOLLOW_PATH') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a follow path constraint</i><br>
