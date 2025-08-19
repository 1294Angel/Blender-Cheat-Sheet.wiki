# Access all objects in the Blender file
bpy.data.objects
> # Returns a collection of all objects. You can access by name:
> # obj = bpy.data.objects["Cube"]

# Access meshes in the file
bpy.data.meshes
> # Returns a collection of all mesh datablocks
> # mesh = bpy.data.meshes["CubeMesh"]

# Access armatures
bpy.data.armatures
# Returns all armature datablocks
# armature = bpy.data.armatures["Armature"]

# Access materials
bpy.data.materials
# Returns all materials
# mat = bpy.data.materials["MaterialName"]

# Access cameras
bpy.data.cameras
# Returns all camera datablocks
# cam = bpy.data.cameras["Camera"]

# Access lights
bpy.data.lights
# Returns all light datablocks
# light = bpy.data.lights["Light"]

# Access curves
bpy.data.curves
# Returns all curve datablocks
# curve = bpy.data.curves["BezierCurve"]

# Access scenes
bpy.data.scenes
# Returns all scenes
# scene = bpy.data.scenes["Scene"]

# Access collections
bpy.data.collections
# Returns all collections
# coll = bpy.data.collections["Collection"]

# Access images
bpy.data.images
# Returns all image datablocks
# img = bpy.data.images["Texture"]

# Access the active object in the current context
bpy.context.object
# Returns the currently active object in the scene
# obj = bpy.context.object

# Access all selected objects in the current context
bpy.context.selected_objects
# Returns a list of selected objects
# selected = bpy.context.selected_objects

# Access all selected editable objects (depends on mode)
bpy.context.selected_editable_objects
# Returns selected objects that are editable in the current mode

# Access the current scene
bpy.context.scene
# Returns the currently active scene
# scene = bpy.context.scene

# Access the current collection (view layer context)
bpy.context.collection
# Returns the active collection in the view layer

# Access the current view layer
bpy.context.view_layer
# Returns the active view layer
# view_layer = bpy.context.view_layer

# Access current mode
bpy.context.mode
# Returns the current mode as a string, e.g. 'OBJECT', 'EDIT', 'POSE', 'SCULPT'

# Access active object’s data
bpy.context.object.data
# Returns the data-block of the active object (mesh, curve, armature, etc.)
# mesh_data = bpy.context.object.data

# Access active object’s modifiers
bpy.context.object.modifiers
# Returns all modifiers on the active object

# Access active object’s constraints
bpy.context.object.constraints
# Returns all constraints on the active object

# Access active object’s materials
bpy.context.object.material_slots
# Returns a list of material slots
# mat_slot = bpy.context.object.material_slots[0]

# Access active object’s animation data
bpy.context.object.animation_data
# Returns animation data block
# anim_data = bpy.context.object.animation_data

# Access selected objects in active collection
bpy.context.view_layer.objects.selected
# Returns selected objects in the active view layer

# Access active object’s pose (for armatures)
bpy.context.object.pose
# Returns pose data (bones) for armature objects
