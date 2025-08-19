bpy.ops.object.select_all(action='SELECT')        # Select all objects.
bpy.ops.object.select_all(action='DESELECT')      # Deselect all objects.
bpy.ops.object.select_by_type(type='MESH')        # Select all objects of a type.
bpy.ops.object.delete()                            # Delete selected objects.
bpy.ops.object.duplicate_move()                   # Duplicate selected objects.
bpy.ops.object.join()                             # Join selected objects into one.
bpy.ops.object.origin_set(type='ORIGIN_CENTER_OF_MASS') # Set origin point.
bpy.ops.object.parent_set(type='OBJECT')         # Parent selected objects to active object.
bpy.ops.object.parent_clear(type='CLEAR_KEEP_TRANSFORM') # Clear parent but keep transforms.
bpy.ops.object.convert(target='MESH')            # Convert object to mesh.
bpy.ops.object.modifier_add(type='SUBSURF')      # Add a subdivision surface modifier.
bpy.ops.object.modifier_apply(modifier='Subdivision') # Apply a specific modifier.
bpy.ops.object.shade_smooth()                     # Enable smooth shading.
bpy.ops.object.shade_flat()                       # Enable flat shading.
bpy.ops.mesh.primitive_cube_add()                 # Add a cube.
bpy.ops.mesh.primitive_uv_sphere_add()           # Add a UV sphere.
bpy.ops.mesh.primitive_plane_add()               # Add a plane.
bpy.ops.mesh.extrude_region_move()               # Extrude selected vertices/faces.
bpy.ops.mesh.subdivide()                          # Subdivide selected edges/faces.
bpy.ops.mesh.merge(type='CENTER')                # Merge vertices at center.
bpy.ops.mesh.remove_doubles()                     # Merge duplicate vertices.
bpy.ops.mesh.bevel(offset=0.1, segments=3)       # Bevel selected edges.
bpy.ops.mesh.loopcut_slide()                      # Add loop cuts and slide.
bpy.ops.transform.translate(value=(1,0,0))       # Move selected objects.
bpy.ops.transform.rotate(value=1.57, orient_axis='Z') # Rotate around an axis (radians).
bpy.ops.transform.resize(value=(2,2,2))          # Scale selected objects.
bpy.ops.object.material_slot_add()              # Add a material slot.
bpy.ops.object.material_slot_remove()           # Remove a material slot.
bpy.ops.material.new()                           # Create a new material.
bpy.ops.image.open(filepath="path/to/image.png") # Load an image.
bpy.ops.text.run_script()                        # Run a text data-block as a script.
bpy.ops.wm.save_as_mainfile(filepath="path.blend") # Save the Blender file.
bpy.ops.wm.open_mainfile(filepath="path.blend")    # Open a Blender file.
bpy.ops.wm.quit_blender()                        # Quit Blender.
