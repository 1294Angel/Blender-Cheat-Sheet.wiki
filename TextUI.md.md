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
# Boolean
bpy.props.BoolProperty(
    name="",
    description="",
    default=False,
    options={'ANIMATABLE'},
    override={'LIBRARY_OVERRIDABLE'},
    subtype='NONE'   # 'NONE', 'LAYER', 'TOGGLE', 'FILE_PATH', 'DIR_PATH'
)

# Integer
bpy.props.IntProperty(
    name="",
    description="",
    default=0,
    min=-100, max=100,
    soft_min=0, soft_max=10,
    step=1,
    options={'ANIMATABLE'}
)

# Float
bpy.props.FloatProperty(
    name="",
    description="",
    default=0.0,
    min=-100.0, max=100.0,
    soft_min=0.0, soft_max=10.0,
    precision=3,
    step=1,
    unit='NONE',     # 'LENGTH', 'AREA', 'VOLUME', 'ROTATION', etc.
    subtype='NONE'   # 'ANGLE', 'COLOR', 'PERCENTAGE', etc.
)

# String
bpy.props.StringProperty(
    name="",
    description="",
    default="",
    maxlen=0,
    subtype='NONE',  # 'FILE_PATH', 'DIR_PATH', 'FILENAME', 'BYTE_STRING'
    options={'TEXTEDIT_UPDATE'}
)

# Enum
bpy.props.EnumProperty(
    name="",
    description="",
    items=[("OPT1", "Option 1", "Tooltip 1"), ("OPT2", "Option 2", "Tooltip 2")],
    default="OPT1",
    options={'ENUM_FLAG'},   # multi-select if flag
)

```
 -------------------------------
# Panels
 -------------------------------
```python
bpy.types.Panel
    bl_idname      # "OBJECT_PT_my_panel"
    bl_label       # "My Panel"
    bl_space_type  # 'VIEW_3D', 'PROPERTIES', 'IMAGE_EDITOR', 'NODE_EDITOR', etc.
    bl_region_type # 'UI', 'TOOLS', 'HEADER', 'WINDOW'
    bl_category    # Sidebar tab (only for 'UI' region panels)
    bl_context     # Optional context ("object", "mesh", "scene", "modifier")

# Typical Panel Template
class MyPanel(bpy.types.Panel):
    bl_idname = "OBJECT_PT_my_panel"
    bl_label = "My Panel"
    bl_space_type = 'VIEW_3D'
    bl_region_type = 'UI'
    bl_category = "Custom"

    def draw(self, context):
        layout = self.layout
        layout.label(text="Hello World")

```
 -------------------------------
 UI Basic Widgets
 -------------------------------
```python
layout.label(text="", icon='NONE', icon_value=0)
layout.separator()
layout.split(factor=0.5, align=False)
layout.row(align=False)
layout.column(align=False)
layout.box()


```
 -------------------------------
 UI Property Draws
 -------------------------------
```python
layout.prop(obj, "prop_name", text="", toggle=False, slider=False, expand=False, emboss=True, icon='NONE')
layout.prop_menu_enum(obj, "prop_name", text="")

layout.operator("object.custom_operator", text="Run Operator", icon='PLAY')
layout.operator_menu_enum("object.custom_operator", "prop_enum", text="Choose Option")

layout.prop_search(obj, "prop_name", search_data=bpy.data, search_property="objects", text="Search Object")


```
 -------------------------------
 UI Toggles & Enums
 -------------------------------
```python
layout.prop_enum(obj, "enum_prop", "OPT1", text="Option 1", icon='NONE')
layout.prop_enum(obj, "enum_prop", "OPT2", text="Option 2", icon='NONE')

layout.prop_tabs_enum(obj, "enum_prop")
```
 -------------------------------
 UI Templates (Specialized UI Blocks)
 -------------------------------
```python

layout.template_list("UI_UL_list", "unique_id", data, "collection", data, "active_index", rows=3)
layout.template_icon_view(obj, "prop_name")
layout.template_ID(obj, "prop_name", new="object.new", unlink="object.unlink")
layout.template_preview(obj, "preview_property")

layout.template_color_picker(obj, "color_prop", value_slider=True)
layout.template_palette(obj, "palette_prop", color=True)

layout.template_curve_mapping(obj, "curve_prop", type='NONE')
layout.template_curve_profile(obj, "curve_prop")
layout.template_histogram(obj, "histogram_prop")
layout.template_image_preview(image, show_buttons=True)

```
 -------------------------------
 UI Layout Elements
 -------------------------------
```python
row = layout.row(align=True)
row.operator("transform.translate", text="Move X").value = (1, 0, 0)
row.operator("transform.translate", text="Move Y").value = (0, 1, 0)
```

