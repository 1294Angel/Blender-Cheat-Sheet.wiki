# Objects
bpy.data.objects                     # All objects in the file
bpy.data.objects.new(name, object_data=None)   # Create new object
bpy.data.objects.remove(obj)          # Remove object

# Meshes & Armatures
bpy.data.meshes                       # All mesh datablocks
bpy.data.meshes.new(name)             # Create new mesh
bpy.data.armatures                    # All armature datablocks
bpy.data.armatures.new(name)          # Create new armature

# Materials
bpy.data.materials                     # All materials
bpy.data.materials.new(name)          # Create new material

# Textures & Images
bpy.data.textures                      # All textures
bpy.data.images                        # All images
bpy.data.images.load(filepath)         # Load image from disk
bpy.data.images.new(name, width, height)  # Create new image

# Scenes
bpy.data.scenes                        # All scenes
bpy.data.scenes.new(name)              # Create new scene
bpy.data.scenes.remove(scene)          # Remove a scene

# Cameras & Lights
bpy.data.cameras                       # All cameras
bpy.data.lights                        # All lights

# Collections
bpy.data.collections                   # All collections
bpy.data.collections.new(name)         # Create new collection

# Current context
bpy.context.object                     # Active object
bpy.context.selected_objects           # Selected objects
bpy.context.scene                      # Current scene
bpy.context.collection                 # Active collection
bpy.context.view_layer                 # Active view layer
bpy.context.mode                        # Current mode ('OBJECT', 'EDIT', etc.)
bpy.context.space_data                 # Contextual space info (e.g., 3D view)
bpy.context.area                        # Current area (info, 3D view, etc.)
bpy.context.region                      # Region of current area
bpy.context.region_data                 # Region-specific data (like 3D view camera)
bpy.context.window                       # Current window
bpy.context.window_manager              # Window manager

# Example usage
for obj in bpy.data.objects:
    print(obj.name, obj.type)

for img in bpy.data.images:
    print(img.name, img.size)
