# Properties<br>

<pre>
<code>
my_string: bpy.props.StringProperty(
    name="My String",                 <!-- Display name in UI -->
    description="A string property example",  <!-- Tooltip -->
    default="Default Text",           <!-- Default value -->
    maxlen=1024,                      <!-- Maximum string length -->
    options={
        'HIDDEN',                     <!-- Do not show in UI -->
        'SKIP_SAVE',                  <!-- Do not save to .blend file -->
        'ANIMATABLE',                 <!-- Can be keyframed -->
        'LIBRARY_EDITABLE',           <!-- Can be edited on linked library data -->
    },
    subtype='NONE',                   <!-- UI behavior -->
        <!-- Possible subtypes:
            'NONE' -> normal text field
            'FILE_PATH' -> file selector
            'DIR_PATH' -> directory selector
            'PASSWORD' -> hidden text field
            'COLOR' -> string interpreted as color
            'EMAIL' -> email input
        -->
    update=None,                      <!-- Function called when value changes -->
    get=None,                         <!-- Custom getter function -->
    set=None                          <!-- Custom setter function -->
)
</code>
</pre>

# Integer Property<br>
<code>my_int: bpy.props.IntProperty(</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>name="My Int",</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>description="An integer property example",</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>default=10, min=0, max=100, soft_min=0, soft_max=50,</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Value bounds</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>step=1, subtype='NONE',</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Step for UI / subtype (PIXEL, ANGLE, etc.)</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>update=None, get=None, set=None, options={'ANIMATABLE'}</code><br>
<code>)</code><br><br>

# Float Property<br>
<code>my_float: bpy.props.FloatProperty(</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>name="My Float",</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>description="A float property example",</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>default=0.5, min=0.0, max=1.0, soft_min=0.0, soft_max=1.0,</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>step=1, precision=3, subtype='NONE',</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">UI step, decimal precision, subtype</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>update=None, get=None, set=None, options={'ANIMATABLE'}</code><br>
<code>)</code><br><br>

# Boolean Property<br>
<code>my_bool: bpy.props.BoolProperty(</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>name="My Bool",</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>description="A boolean property example",</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>default=False,</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Default True/False</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>update=None, get=None, set=None, options={'ANIMATABLE'}</code><br>
<code>)</code><br><br>

# Enum Property<br>
<code>my_enum: bpy.props.EnumProperty(</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>name="My Enum",</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>description="An enum property example",</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>items=[</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>('OPT1', "Option 1", "Tooltip 1"),</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>('OPT2', "Option 2", "Tooltip 2"),</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>],</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>default='OPT1',</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>update=None, get=None, set=None, options={'ANIMATABLE'}</code><br>
<code>)</code><br><br>

# Pointer Property<br>
<code>my_pointer: bpy.props.PointerProperty(</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>name="My Pointer",</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>description="A pointer property example",</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>type=bpy.types.Object,</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Target Blender type</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>poll=None, update=None, get=None, set=None, options={'ANIMATABLE'}</code><br>
<code>)</code><br><br>

# Collection Property<br>
<code>my_collection: bpy.props.CollectionProperty(</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>name="My Collection",</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>description="A collection property example",</code><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>type=bpy.types.MyCustomType,</code> &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Item type for collection</i><br>
&nbsp;&nbsp;&nbsp;&nbsp;<code>update=None, get=None, set=None, options={'ANIMATABLE'}</code><br>
<code>)</code><br><br>



