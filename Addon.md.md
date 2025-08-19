# Addon registration
bpy.utils.register_class(MyOperator)       # Register a class (operator, panel, etc.)
bpy.utils.unregister_class(MyOperator)     # Unregister a class

bpy.utils.register_module(__name__)       # Register all classes in a module
bpy.utils.unregister_module(__name__)     # Unregister all classes in a module

# Paths & file utilities
bpy.path.abspath("//")                     # Path to current blend file
bpy.path.basename("/path/to/file")         # Get filename from path
bpy.path.dirname("/path/to/file")          # Get directory from path
bpy.path.join(path1, path2)                # Join paths
bpy.path.ensure_ext("/path/file", ".blend") # Ensure file extension

# Addon preferences
bpy.context.preferences.addons             # Access installed addons
addon_prefs = bpy.context.preferences.addons["my_addon"].preferences
addon_prefs.my_property                     # Access addon-specific properties

# System info
bpy.app.version                             # Blender version tuple (major, minor, patch)
bpy.app.build_commit                        # Git commit hash of build
bpy.app.build_date                          # Build date string
bpy.app.debug                               # Debug mode boolean
bpy.app.background                          # Running in background mode

# Timers
bpy.app.timers.register(my_function, first_interval=1.0)
# └─ my_function: function to call repeatedly
# └─ first_interval: seconds until first call

bpy.app.timers.unregister(my_function)      # Stop a registered timer

# File operations
bpy.ops.wm.save_mainfile()                  # Save current blend file
bpy.ops.wm.save_as_mainfile(filepath="path.blend")  # Save as new file
bpy.ops.wm.open_mainfile(filepath="path.blend")     # Open blend file

# Undo/redo
bpy.ops.ed.undo()                           # Undo last operation
bpy.ops.ed.redo()                           # Redo last undone operation

# Operator search / execution
bpy.ops.wm.call_menu(name="TOPBAR_MT_file")  # Call a menu by name
bpy.ops.wm.operator_search()                 # Open operator search dialog

# Console / system output
print("Hello Blender")                       # Standard Python print
bpy.ops.wm.console_write(text="Hello\n")    # Write to Blender console
