<b>Operators (bpy.ops)</b><br>
<i style="font-size: smaller;">Common operations in Blender.</i><br><br>

# Object mode operations<br>
bpy.ops.object.mode_set(mode='EDIT') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Switch object mode ('OBJECT', 'EDIT', etc.)</i><br>
bpy.ops.object.select_all(action='SELECT') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Select all objects</i><br>
bpy.ops.object.select_all(action='DESELECT') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Deselect all objects</i><br>
bpy.ops.object.duplicate() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Duplicate selected objects</i><br>
bpy.ops.object.delete() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Delete selected objects</i><br><br>

# Mesh operations<br>
bpy.ops.mesh.primitive_cube_add() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a cube</i><br>
bpy.ops.mesh.primitive_uv_sphere_add() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a UV sphere</i><br>
bpy.ops.mesh.primitive_plane_add() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a plane</i><br>
bpy.ops.mesh.primitive_cylinder_add() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add a cylinder</i><br><br>

# Transform operations<br>
bpy.ops.transform.translate(value=(x, y, z)) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Move object</i><br>
bpy.ops.transform.rotate(value=angle, orient_axis='X') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Rotate object</i><br>
bpy.ops.transform.resize(value=(x, y, z)) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Scale object</i><br><br>

# Animation & NLA<br>
bpy.ops.nla.bake(frame_start=1, frame_end=250, only_selected=True, visual_keying=True, clear_constraints=False, use_current_action=True) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Bake animation to keyframes</i><br>
bpy.ops.screen.animation_play() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Toggle animation playback</i><br><br>

# Text & scripting<br>
bpy.ops.text.run_script(text="TextName") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Run a text block</i><br><br>

# Menus<br>
bpy.ops.wm.call_menu(name="OBJECT_MT_simple_menu") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Call a menu</i><br>
