<b>⚡ Operators (<code>bpy.ops</code>)</b><br>
<i>Common operations in Blender:</i><br><br>

<b>Object Mode</b><br>
<code>bpy.ops.object.mode_set(mode='EDIT')</code> &nbsp;# Switch object mode (OBJECT, EDIT, POSE, etc.)<br>
<code>bpy.ops.object.select_all(action='SELECT')</code> &nbsp;# Select all objects<br>
<code>bpy.ops.object.select_all(action='DESELECT')</code> &nbsp;# Deselect all objects<br>
<code>bpy.ops.object.duplicate()</code> &nbsp;# Duplicate selected objects<br>
<code>bpy.ops.object.delete()</code> &nbsp;# Delete selected objects<br>
<code>bpy.ops.object.join()</code> &nbsp;# Join selected objects into one<br>
<code>bpy.ops.object.origin_set(type='ORIGIN_CENTER_OF_MASS')</code> &nbsp;# Set origin of object<br>
<code>bpy.ops.object.shade_smooth()</code> &nbsp;# Smooth shading<br>
<code>bpy.ops.object.shade_flat()</code> &nbsp;# Flat shading<br>
<code>bpy.ops.object.convert(target='MESH')</code> &nbsp;# Convert object type<br>

<b>Mesh Primitives</b><br>
<code>bpy.ops.mesh.primitive_cube_add()</code> &nbsp;# Add a cube<br>
<code>bpy.ops.mesh.primitive_uv_sphere_add()</code> &nbsp;# Add a UV sphere<br>
<code>bpy.ops.mesh.primitive_cylinder_add()</code> &nbsp;# Add a cylinder<br>
<code>bpy.ops.mesh.primitive_plane_add()</code> &nbsp;# Add a plane<br>
<code>bpy.ops.mesh.primitive_cone_add()</code> &nbsp;# Add a cone<br>

<b>Mesh Editing</b><br>
<code>bpy.ops.mesh.subdivide(number_cuts=1)</code> &nbsp;# Subdivide selected faces<br>
<code>bpy.ops.mesh.extrude_region_move()</code> &nbsp;# Extrude selected geometry<br>

<b>Transforms</b><br>
<code>bpy.ops.transform.translate(value=(1,0,0))</code> &nbsp;# Translate object<br>
<code>bpy.ops.transform.rotate(value=1.5708, orient_axis='Z')</code> &nbsp;# Rotate object<br>
<code>bpy.ops.transform.resize(value=(2,2,2))</code> &nbsp;# Scale object<br>

<b>View / Camera</b><br>
<code>bpy.ops.view3d.camera_to_view_selected()</code> &nbsp;# Align camera to selected<br>
<code>bpy.ops.view3d.view_all(center=True)</code> &nbsp;# Frame all objects<br>

<b>Parenting & Constraints</b><br>
<code>bpy.ops.object.parent_set(type='OBJECT', keep_transform=True)</code> &nbsp;# Parent objects<br>
<code>bpy.ops.object.track_set(type='TRACKTO')</code> &nbsp;# Track object to another<br>
<code>bpy.ops.object.constraint_add(type='FOLLOW_PATH')</code> &nbsp;# Add a follow path constraint<br>
