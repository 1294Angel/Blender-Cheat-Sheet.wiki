-------------------------------
 Operators (bpy.ops)
-------------------------------
Common operations in Blender

# Objects
-------------------------------
 Object Data
-------------------------------
```python

#1. Get the active (selected) object
obj = bpy.context.active_object

#2. Get all selected objects
objs = bpy.context.selected_objects

#3. Get selected objects in the active view layer (safer in some cases)
objs = bpy.context.view_layer.objects.selected

#4. Get selected object names
names = [o.name for o in bpy.context.selected_objects]

bpy.data.objects # Access all objects in the current Blender file
    obj.name # String name of the object
    obj.type # Type of object ('MESH', 'LIGHT', 'CAMERA', etc.)
    obj.location # World-space location
    obj.rotation_euler # Euler rotation
    obj.rotation_quaternion # Quaternion rotation
    obj.rotation_axis_angle # Axis-angle rotation
    obj.scale # Object scale
    obj.dimensions # Size in X, Y, Z
    obj.data # Pointer to object’s data-block (Mesh, Curve, etc.)
    obj.modifiers # Modifiers applied
        modifier.name # Modifier name
        modifier.type # Modifier type
    obj.constraints # Object-level constraints
        constraint.name # Constraint name
        constraint.type # Constraint type
    obj.parent # Parent object
    obj.children # Child objects
    obj.vertex_groups # Vertex groups
        vg.name # Vertex group name
        vg.index # Vertex group index
```
-------------------------------
 Camera Data
-------------------------------
```python
bpy.data.cameras # Access all camera data-blocks
    cam.name # Name of the camera
    cam.type # Camera type ('PERSP', 'ORTHO', 'PANO')
    cam.lens # Focal length
    cam.sensor_width # Sensor width
    cam.sensor_height # Sensor height
    cam.sensor_fit # Fit mode ('AUTO', 'HORIZONTAL', 'VERTICAL')
    cam.clip_start # Near clipping distance
    cam.clip_end # Far clipping distance
    cam.dof # Depth of field settings
        cam.dof.focus_distance # Focus distance for DOF
        cam.dof.aperture_fstop # Aperture F-stop
```
-------------------------------
 Light Data
-------------------------------
```python
bpy.data.lights # Access all light data-blocks
    light.name # Light name
    light.type # Light type ('POINT', 'SUN', 'SPOT', 'AREA')
    light.color # RGB color of light
    light.energy # Strength/intensity of light
    light.shadow_soft_size # Softness of shadow
    light.use_shadow # Whether shadows are enabled
```
-------------------------------
 Curve Data
-------------------------------
```python
bpy.data.curves # Access all curve objects
    curve.name # Name of curve
    curve.dimensions # '2D' or '3D'
    curve.resolution_u # Resolution along U
    curve.bevel_depth # Bevel depth
    curve.bevel_resolution # Bevel resolution
    curve.splines # Splines in curve
        spline.type # Spline type ('BEZIER', 'NURBS', 'POLY')
        spline.points # Control points for POLY/NURBS
            point.co # Coordinates of point
        spline.bezier_points # Bezier points
            bp.co # Control point coordinates
            bp.handle_left # Left handle
            bp.handle_right # Right handle
            bp.handle_left_type # Handle type
            bp.handle_right_type # Handle type
        spline.use_cyclic_u # Cyclic (closed) spline
        spline.resolution_u # Resolution per spline
```
-------------------------------
 Metaball Data
-------------------------------
```python
bpy.data.metaballs # Access metaball objects
    mb.name # Name of metaball
    mb.elements # Elements making up the metaball
        element.co # Coordinates of element
        element.radius # Radius of element
        element.stiffness # Stiffness of element
        element.type # Element type ('BALL', 'ELLIPSOID', 'CAPSULE', etc.)
```


-------------------------------
 Lattice Data
-------------------------------
```python
bpy.data.lattices # Access lattice objects (for deformers)
    lat.name # Lattice name
    lat.points_u # Number of points in U
    lat.points_v # Number of points in V
    lat.points_w # Number of points in W
    lat.points # List of lattice points
        point.co # Local coordinates
        point.select # Selection state
    lat.interpolation_type_u # Interpolation type in U
    lat.interpolation_type_v # Interpolation type in V
    lat.interpolation_type_w # Interpolation type in W
```

-------------------------------
 Grease Pencil Data
-------------------------------
```python
bpy.data.grease_pencils # Access all Grease Pencil objects
    gp.name # Name of GP object
    gp.layers # Layers in GP object
        layer.name # Layer name
        layer.frames # Frames in layer
            frame.frame_number # Frame number
            frame.strokes # Strokes in frame
                stroke.points # Points in stroke
                    point.co # Coordinates of point
                    point.pressure # Pressure of stroke
                    point.strength # Opacity/strength
```

-------------------------------
 Armature Data
-------------------------------
```python
bpy.data.armatures # Access all armatures (skeletons)
    arm.name # Name of armature
    arm.edit_bones # Edit mode bones
        ebone.name # Name of edit bone
        ebone.head # Head location
        ebone.tail # Tail location
        ebone.parent # Parent edit bone
        ebone.use_connect # True if connected to parent
    arm.bones # Rest pose bones
        bone.name # Name of bone
        bone.head_local # Local head coordinates
        bone.tail_local # Local tail coordinates
        bone.parent # Parent bone
        bone.children # Child bones
        bone.use_inherit_rotation # Inherit rotation from parent
    arm.pose.bones # Pose mode bones
        pbone.name # Pose bone name
        pbone.location # Pose location
        pbone.rotation_euler # Euler rotation
        pbone.rotation_quaternion # Quaternion rotation
        pbone.rotation_axis_angle # Axis-angle rotation
        pbone.scale # Pose bone scale
        pbone.constraints # Constraints on pose bone
            con.name # Constraint name
            con.type # Constraint type
            con.target # Target object
```
# Meshes and Geometry

-------------------------------
 Mesh Data
-------------------------------
```python
bpy.data.meshes # Access all mesh data-blocks
    mesh.name # Name of the mesh
    mesh.vertices # Vertices in mesh
        vert.co # Vertex coordinates
        vert.normal # Vertex normal
        vert.select # Selection state
    mesh.edges # Edges in mesh
        edge.vertices # Indices of vertices making edge
        edge.select # Selection state
    mesh.polygons # Polygons/faces in mesh
        poly.vertices # Vertex indices for polygon
        poly.normal # Normal vector
        poly.material_index # Material index
        poly.select # Selection state
    mesh.materials # Materials assigned to mesh
        mat.name # Name of material
    mesh.loops # Loops for connecting vertices and polygons
        loop.vertex_index # Index of vertex
        loop.normal # Loop normal
    mesh.uv_layers # UV layers
        uv_layer.name # Name of UV layer
        uv_layer.data # UV coordinates
            uv_loop.uv # UV vector
    mesh.vertex_colors # Vertex colors
        vcol_layer.name # Name of vertex color layer
        vcol_layer.data # Colors per loop
            vcol.color # RGBA color

```

-------------------------------
 Particle Data
-------------------------------
```python
bpy.data.particles # Access particle systems
    psys.name # Name of particle system
    psys.settings # Pointer to particle settings
        ps.name # Particle settings name
        ps.type # Particle type ('HAIR', 'EMITTER')
        ps.count # Number of particles
        ps.lifetime # Lifetime of particles
        ps.frame_start # Start frame
        ps.frame_end # End frame
        ps.emit_from # Emission source ('FACE', 'VERT')
        ps.physics_type # Physics type ('NEWTON', 'FLUID', 'BOIDS')
        ps.use_rotations # Whether particles have rotation
        ps.size # Particle size

```
# Materials and Textures



-------------------------------
 Material Data
-------------------------------
```python
bpy.data.materials # Access all materials
    mat.name # Material name
    mat.use_nodes # Whether material uses nodes
    mat.node_tree # Node tree for material
        node.name # Node name
        node.type # Node type ('BSDF_PRINCIPLED', 'TEX_IMAGE', etc.)
        node.location # Node location in editor
        node.inputs # Input sockets
        node.outputs # Output sockets
    mat.diffuse_color # Base color (RGBA)
    mat.specular_intensity # Specular strength

```

-------------------------------
 Texture Data
-------------------------------
```python
bpy.data.textures # Access all textures
    tex.name # Texture name
    tex.type # Texture type ('IMAGE', 'CLOUDS', etc.)
    tex.image # Image data-block (if applicable)
    tex.use_color_ramp # Whether color ramp is applied

```

-------------------------------
 Image Data
-------------------------------
```python
bpy.data.images # Access all images loaded in Blender
    img.name # Image name
    img.size[0] # Width in pixels
    img.size[1] # Height in pixels
    img.filepath # File path
    img.channels # Number of color channels
    img.pixels # Pixel values
    img.depth # Bit depth
    img.is_dirty # True if image has unsaved changes

```

-------------------------------
 Node Data
-------------------------------
```python
bpy.data.node_groups # Access all node groups (shader, geometry, etc.)
    ng.name # Node group name
    ng.nodes # Nodes in group
        node.name # Node name
        node.type # Node type
        node.inputs # Input sockets
        node.outputs # Output sockets
    ng.inputs # Group inputs
    ng.outputs # Group outputs
```

# Animation



-------------------------------
 Actions Data
-------------------------------
```python
bpy.data.actions # Access all animation actions
    action.name # Action name
    action.fcurves # F-Curves in action
        fcurve.data_path # Path to animated property
        fcurve.array_index # Array index (for vector properties)
        fcurve.keyframe_points # Keyframes
            kf.co # Frame and value (Vector2: frame, value)
            kf.handle_left # Left handle coordinates
            kf.handle_right # Right handle coordinates
            kf.interpolation # Interpolation type ('LINEAR', 'BEZIER', etc.)
        fcurve.extrapolation # Extrapolation type
        fcurve.mute # Whether fcurve is muted
```

# Scenes and Environment


-------------------------------
 SceneData
-------------------------------
```python

bpy.data.scenes # Access all scenes
    scene.name # Scene name
    scene.frame_start # Start frame
    scene.frame_end # End frame
    scene.frame_current # Current frame
    scene.render.resolution_x # Render width
    scene.render.resolution_y # Render height
    scene.world # Pointer to world/environment settings
    scene.collection # Master collection for objects

```

-------------------------------
 World / Env Data
-------------------------------
```python
bpy.data.worlds # Access world/environment settings
    world.name # World name
    world.use_nodes # Whether world uses nodes
    world.node_tree # Node tree for environment
        node.name # Node name
        node.type # Node type
        node.inputs # Node inputs
        node.outputs # Node outputs
    world.color # Background color (RGB)

```

-------------------------------
 Collection Data
-------------------------------
```python
bpy.data.collections # Access all collections (groups of objects)
    col.name # Collection name
    col.objects # Objects in collection
    col.children # Child collections
    col.hide_viewport # Hidden in viewport
    col.hide_render # Hidden in render


# UI and Preferences


-------------------------------
 Screen Data
-------------------------------
```python
bpy.data.screens # Access screen layouts
    screen.name # Screen layout name
    screen.areas # UI areas
        area.type # Area type ('VIEW_3D', 'OUTLINER', etc.)
        area.spaces # Spaces within area

```

-------------------------------
 Window Manager Data
-------------------------------
```python
bpy.data.window_managers # Access window managers
    wm.keyconfigs # Key configurations
    wm.windows # List of windows
    wm.clipboard # Clipboard content

```

-------------------------------
 User Preferences Data
-------------------------------
```python
bpy.data.preferences # Access user preferences (add-ons, input, etc.)
    prefs.addons # List of add-ons
        addon.module # Add-on module name
        addon.show_expanded # Expanded state
        addon.enabled # Enabled state
    prefs.inputs # Input preferences
    prefs.system # System preferences

```
# Media

-------------------------------
 SoundData
-------------------------------
```python

bpy.data.sounds # Access audio files loaded in Blender
    sound.name # Sound name
    sound.filepath # File path
    sound.packed_file # Pointer if packed in blend
    sound.channels # Number of channels
    sound.duration # Duration in seconds
    sound.frame_start # Start frame

```

-------------------------------
 Movie Clip Data
-------------------------------
```python
bpy.data.movieclips # Access movie clip data (tracking/compositing)
    clip.name # Clip name
    clip.filepath # File path
    clip.frame_start # Start frame
    clip.frame_end # End frame
    clip.fps # Frames per second
    clip.tracking # Tracking data
    clip.use_proxy # Whether using proxy
    clip.proxy.build_25 # 25% resolution proxy
```

-------------------------------
 Font Data
-------------------------------
```python
bpy.data.fonts # Access fonts
    font.name # Font name
    font.filepath # File path

```

-------------------------------
 Brush Data
-------------------------------
```python
bpy.data.brushes # Access brushes (sculpt/paint/etc.)
    brush.name # Brush name
    brush.size # Brush size
    brush.strength # Brush strength
    brush.use_pressure_size # Use pressure for size
    brush.use_pressure_strength # Use pressure for strength
    brush.color # Brush color

```

-------------------------------
 Text Data
-------------------------------
```python
bpy.data.texts # Access text data-blocks (scripts, notes)
    text.name # Name of text block
    text.lines # Lines in text
        line.body # Content of line
    text.is_in_memory # True if text is unsaved
    text.filepath # File path if saved
```