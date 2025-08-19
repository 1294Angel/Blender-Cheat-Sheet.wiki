
```
 -------------------------------
 Addon registration
 -------------------------------
```python
bpy.utils.register_class(MyOperator) # Register a class (operator, panel, etc.)
bpy.utils.unregister_class(MyOperator) # Unregister a class

bpy.utils.register_module(__name__) # Register all classes in a module
bpy.utils.unregister_module(__name__) # Unregister all classes in a module

```
 -------------------------------
 Paths & file utilities
 -------------------------------
```python
bpy.path.abspath("//") # Path to current blend file
bpy.path.basename("/path/to/file") # Get filename from path
bpy.path.dirname("/path/to/file") # Get directory from path
bpy.path.join(path1, path2) # Join paths
bpy.path.ensure_ext("/path/file", ".blend") # Ensure file extension

```
 -------------------------------
 Addon preferences
 -------------------------------
```python
bpy.context.preferences.addons # Access installed addons
addon_prefs = bpy.context.preferences.addons["my_addon"].preferences # Get preferences for a specific addon
addon_prefs.my_property # Access a property from the addon preferences

```
 -------------------------------
 System info
 -------------------------------
```python
bpy.app.version # Blender version tuple (major, minor, patch)
bpy.app.build_commit # Git commit hash of build
bpy.app.build_date # Build date string
bpy.app.debug # Debug mode boolean
bpy.app.background # Running in background mode
