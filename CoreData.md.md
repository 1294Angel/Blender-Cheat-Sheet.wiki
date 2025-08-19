<b>⚡ Operators (bpy.ops)</b><br>
<i style="font-size: smaller;">Common operations in Blender.</i><br><br>

# Object Mode<br>
<code>bpy.ops.object.mode_set(mode='EDIT')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Switch object mode (OBJECT, EDIT, POSE, etc.)</i><br>
<code>bpy.ops.object.select_all(action='SELECT')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Select all objects</i><br>
<code>bpy.ops.object.select_all(action='DESELECT')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Deselect all objects</i><br>
<code>bpy.ops.object.duplicate()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Duplicate selected objects</i><br>
<code>bpy.ops.object.delete()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Delete selected objects</i><br>
<code>bpy.ops.object.join()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Join selected objects into one</i><br>
<code>bpy.ops.object.origin_set(type='ORIGIN_CENTER_OF_MASS')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Set origin of object</i><br>
<code>bpy.ops.object.shade_smooth()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Smooth shading</i><br>
<code>bpy.ops.object.shade_flat()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Flat shading</i><br>
<code>bpy.ops.object.convert(target='MESH')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Convert object type</i><br><br>

# Mesh Primitives<br>
<code>bpy.ops.mesh.primitive_cube_add()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a cube</i><br>
<code>bpy.ops.mesh.primitive_uv_sphere_add()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a UV sphere</i><br>
<code>bpy.ops.mesh.primitive_cylinder_add()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a cylinder</i><br>
<code>bpy.ops.mesh.primitive_plane_add()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a plane</i><br>
<code>bpy.ops.mesh.primitive_cone_add()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a cone</i><br><br>

# Mesh Editing<br>
<code>bpy.ops.mesh.subdivide(number_cuts=1)</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Subdivide selected faces</i><br>
<code>bpy.ops.mesh.extrude_region_move()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Extrude selected geometry</i><br><br>

# Transforms<br>
<code>bpy.ops.transform.translate(value=(1,0,0))</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Translate object</i><br>
<code>bpy.ops.transform.rotate(value=1.5708, orient_axis='Z')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Rotate object</i><br>
<code>bpy.ops.transform.resize(value=(2,2,2))</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Scale object</i><br><br>

# View / Camera<br>
<code>bpy.ops.view3d.camera_to_view_selected()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Align camera to selected</i><br>
<code>bpy.ops.view3d.view_all(center=True)</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Frame all objects</i><br><br>

# Parenting & Constraints<br>
<code>bpy.ops.object.parent_set(type='OBJECT', keep_transform=True)</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Parent objects</i><br>
<code>bpy.ops.object.track_set(type='TRACKTO')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Track object to another</i><br>
<code>bpy.ops.object.constraint_add(type='FOLLOW_PATH')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a follow path constraint</i><br>
