# Text<br>

-------------------------------
 Operators
 -------------------------------
```python
bpy.types.Operator                      # Base class for custom operators
bpy.ops.object.custom_operator()        # Call an operator (built-in or custom)
bpy.types.Operator.bl_idname             # Unique operator identifier (string)
bpy.types.Operator.bl_label              # Display name in UI (string)
bpy.types.Operator.bl_description        # Tooltip description (string)
bpy.types.Operator.bl_options            # Operator options ('REGISTER', 'UNDO', etc.)
```
 -------------------------------
 Properties in Operators and Panels
 -------------------------------
```python
bpy.props.BoolProperty(name="", default=False)
bpy.props.IntProperty(name="", default=0, min=0, max=100)
bpy.props.FloatProperty(name="", default=0.0, min=0.0, max=1.0)
bpy.props.StringProperty(name="", default="")
bpy.props.EnumProperty(name="", items=[]) 
# └─ name: display name
# └─ default: default value
# └─ min/max: numeric limits
# └─ items: list of tuples (identifier, name, description)
```
 -------------------------------
# Panels
 -------------------------------
```python
bpy.types.Panel                         # Base class for custom panels
Panel.bl_idname                           # Unique panel identifier
Panel.bl_label                            # Display name in UI
Panel.bl_category                         # Tab name in sidebar
Panel.bl_space_type                        # UI space (VIEW_3D, PROPERTIES, etc.)
Panel.bl_region_type                       # Region type (WINDOW, UI)
Panel.bl_context                           # Context for panels (object, mesh, scene)
```