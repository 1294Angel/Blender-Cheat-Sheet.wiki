<b>Properties & Attributes (bpy.props)</b><br>
<i style="font-size: smaller;">Define custom properties for Blender objects, scenes, and operators.</i><br><br>

# Basic property types<br>
bpy.props.BoolProperty(name="", default=False, description="") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Boolean property (True/False)</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;name &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">The display name of the property</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;default &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Default value (True/False)</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;description &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Tooltip description</i><br><br>

bpy.props.IntProperty(name="", default=0, min=0, max=100, description="") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Integer property</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;min &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Minimum allowed value</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;max &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Maximum allowed value</i><br><br>

bpy.props.FloatProperty(name="", default=0.0, min=0.0, max=100.0, description="") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Floating-point property</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;min &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Minimum allowed value</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;max &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Maximum allowed value</i><br><br>

bpy.props.StringProperty(name="", default="", description="", maxlen=1024) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">String property</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;maxlen &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Maximum string length</i><br><br>

bpy.props.EnumProperty(items=[], name="", description="") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Dropdown selection property</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;items &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">List of tuples: (identifier, name, description)</i><br><br>

# Example usage<br>
class MySettings(bpy.types.PropertyGroup):<br>
&nbsp;&nbsp;&nbsp;&nbsp;my_bool: bpy.props.BoolProperty(name="Enable Feature", default=True)<br>
&nbsp;&nbsp;&nbsp;&nbsp;my_int: bpy.props.IntProperty(name="Count", default=5, min=0, max=20)<br>
&nbsp;&nbsp;&nbsp;&nbsp;my_float: bpy.props.FloatProperty(name="Scale", default=1.0, min=0.0, max=10.0)<br>
&nbsp;&nbsp;&nbsp;&nbsp;my_string: bpy.props.StringProperty(name="Label", default="Hello")<br>
&nbsp;&nbsp;&nbsp;&nbsp;my_enum: bpy.props.EnumProperty(items=[('OPT1', 'Option 1', ''), ('OPT2', 'Option 2', '')], name="Options")<br>
