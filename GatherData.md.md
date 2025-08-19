-------------------------------
 Operators (bpy.ops)
-------------------------------
```python

# Common operations in Blender
```
-------------------------------
 Object Mode
-------------------------------
```python
bpy.ops.object.mode_set(mode='EDIT')      # Switch object mode (OBJECT, EDIT, POSE, etc.)
bpy.ops.object.select_all(action='SELECT')      # Select all objects
bpy.ops.object.select_all(action='DESELECT')    # Deselect all objects
bpy.ops.object.duplicate()                      # Duplicate selected objects
bpy.ops.object.delete()                         # Delete selected objects
bpy.ops.object.join()                           # Join selected objects into one
bpy.ops.object.origin_set(type='ORIGIN_CENTER_OF_MASS')  # Set origin of object
bpy.ops.object.shade_smooth()                  # Smooth shading
bpy.ops.object.shade_flat()                    # Flat shading
bpy.ops.object.convert(target='MESH')         # Convert object type

-------------------------------
 Mesh Primitives
-------------------------------
python
bpy.ops.mesh.primitive_cube_add()             # Add a cube
bpy.ops.mesh.primitive_uv_sphere_add()        # Add a UV sphere
bpy.ops.mesh.primitive_cylinder_add()         # Add a cylinder
bpy.ops.mesh.primitive_plane_add()            # Add a plane
bpy.ops.mesh.primitive_cone_add()             # Add a cone
```
-------------------------------
 Mesh Editing
-------------------------------
```python
bpy.ops.mesh.subdivide(number_cuts=1)         # Subdivide selected faces
bpy.ops.mesh.extrude_region_move()            # Extrude selected geometry
```
-------------------------------
 Transforms
-------------------------------
```python
bpy.ops.transform.translate(value=(1,0,0))    # Translate object
bpy.ops.transform.rotate(value=1.5708, orient_axis='Z')  # Rotate object
bpy.ops.transform.resize(value=(2,2,2))       # Scale object
```
-------------------------------
 View / Camera
-------------------------------
```python
bpy.ops.view3d.camera_to_view_selected()      # Align camera to selected
bpy.ops.view3d.view_all(center=True)          # Frame all objects
```
-------------------------------
 Parenting & Constraints
-------------------------------
```python
bpy.ops.object.parent_set(type='OBJECT', keep_transform=True)  # Parent objects
bpy.ops.object.track_set(type='TRACKTO')                       # Track object to another
bpy.ops.object.constraint_add(type='FOLLOW_PATH')              # Add a follow path constraint
