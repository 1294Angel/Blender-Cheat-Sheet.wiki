<b>Addon registration</b><br>
<i style="font-size: smaller;">Register and unregister classes or modules for Blender addons</i><br><br>

bpy.utils.register_class(MyOperator) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Register a class (operator, panel, etc.)</i><br>
bpy.utils.unregister_class(MyOperator) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Unregister a class</i><br><br>

bpy.utils.register_module(__name__) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Register all classes in a module</i><br>
bpy.utils.unregister_module(__name__) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Unregister all classes in a module</i><br><br>

<b>Paths & file utilities</b><br>
<i style="font-size: smaller;">Common file and path operations</i><br><br>

bpy.path.abspath("//") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Path to current blend file</i><br>
bpy.path.basename("/path/to/file") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Get filename from path</i><br>
bpy.path.dirname("/path/to/file") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Get directory from path</i><br>
bpy.path.join(path1, path2) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Join paths</i><br>
bpy.path.ensure_ext("/path/file", ".blend") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Ensure file extension</i><br><br>

<b>Addon preferences</b><br>
<i style="font-size: smaller;">Access addon-specific settings</i><br><br>

bpy.context.preferences.addons &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Access installed addons</i><br>
addon_prefs = bpy.context.preferences.addons["my_addon"].preferences &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Get preferences for a specific addon</i><br>
addon_prefs.my_property &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Access a property from the addon preferences</i><br><br>

<b>System info</b><br>
<i style="font-size: smaller;">Information about Blender and the environment</i><br><br>

bpy.app.version &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Blender version tuple (major, minor, patch)</i><br>
bpy.app.build_commit &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Git commit hash of build</i><br>
bpy.app.build_date &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Build date string</i><br>
bpy.app.debug &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Debug mode boolean</i><br>
bpy.app.background &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Running in background mode</i><br><br>

<b>Timers</b><br>
<i style="font-size: smaller;">Register and unregister repeating function calls</i><br><br>

bpy.app.timers.register(my_function, first_interval=1.0) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Register a function to be called repeatedly<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; └─ my_function: function to call repeatedly<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; └─ first_interval: seconds until first call</i><br>
bpy.app.timers.unregister(my_function) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Stop a registered timer</i><br><br>

<b>File operations</b><br>
<i style="font-size: smaller;">Saving and opening blend files</i><br><br>

bpy.ops.wm.save_mainfile() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Save current blend file</i><br>
bpy.ops.wm.save_as_mainfile(filepath="path.blend") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Save as new file</i><br>
bpy.ops.wm.open_mainfile(filepath="path.blend") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Open blend file</i><br><br>

<b>Undo/redo</b><br>
<i style="font-size: smaller;">Undo or redo last operations</i><br><br>

bpy.ops.ed.undo() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Undo last operation</i><br>
bpy.ops.ed.redo() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Redo last undone operation</i><br><br>

<b>Operator search / execution</b><br>
<i style="font-size: smaller;">Call menus or search for operators</i><br><br>

bpy.ops.wm.call_menu(name="TOPBAR_MT_file") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Call a menu by name</i><br>
bpy.ops.wm.operator_search() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Open operator search dialog</i><br><br>

<b>Console / system output</b><br>
<i style="font-size: smaller;">Print output to console</i><br><br>

print("Hello Blender") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Standard Python print</i><br>
bpy.ops.wm.console_write(text="Hello\n") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Write to Blender console</i><br>
