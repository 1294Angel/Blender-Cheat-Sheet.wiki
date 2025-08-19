# Animation<br>
<code>bpy.ops.anim.keyframe_insert(type='Location')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Insert keyframe for location</i><br>
<code>bpy.ops.anim.keyframe_insert(type='Rotation')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Insert keyframe for rotation</i><br>
<code>bpy.ops.anim.keyframe_insert(type='Scaling')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Insert keyframe for scale</i><br>
<code>bpy.ops.anim.keyframe_delete()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Delete selected keyframes</i><br>
<code>bpy.ops.anim.channels_select_all(action='SELECT')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Select all F-Curves</i><br>
<code>bpy.ops.anim.channels_select_all(action='DESELECT')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Deselect all F-Curves</i><br><br>

# Scene Operations<br>
<code>bpy.ops.scene.new(type='NEW')</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create a new scene</i><br>
<code>bpy.ops.scene.delete()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Delete current scene</i><br>
<code>bpy.ops.scene.collection_instance_add()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add collection instance to scene</i><br>
<code>bpy.ops.scene.frame_jump(end=False)</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Jump to start or end frame</i><br><br>

# File Operations<br>
<code>bpy.ops.wm.save_mainfile()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Save current blend file</i><br>
<code>bpy.ops.wm.save_as_mainfile(filepath="path.blend")</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Save as new file</i><br>
<code>bpy.ops.wm.open_mainfile(filepath="path.blend")</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Open blend file</i><br>
<code>bpy.ops.wm.read_factory_settings()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Reset Blender to factory settings</i><br>
<code>bpy.ops.wm.quit_blender()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Quit Blender</i><br><br>

# Undo / Redo<br>
<code>bpy.ops.ed.undo()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Undo last operation</i><br>
<code>bpy.ops.ed.redo()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Redo last undone operation</i><br><br>

# Operator Search / Execution<br>
<code>bpy.ops.wm.call_menu(name="TOPBAR_MT_file")</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Call a menu by name</i><br>
<code>bpy.ops.wm.operator_search()</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Open operator search dialog</i><br><br>

# Console / System Output<br>
<code>print("Hello Blender")</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Standard Python print</i><br>
<code>bpy.ops.wm.console_write(text="Hello\n")</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Write to Blender console</i><br>
