import bpy
from bpy.props import *

# Boolean Property
my_bool: BoolProperty(
    name="Enable Feature",
    description="Turn this feature on or off",
    default=True,
    update=None
)
# Options:
# name: Display name in UI
# description: Tooltip text
# default: Initial value (True/False)
# update: Optional function called when value changes

# Integer Property
my_int: IntProperty(
    name="Integer Value",
    description="A simple integer property",
    default=10,
    min=0,
    max=100,
    step=1,
    update=None
)
# Options:
# name: Display name in UI
# description: Tooltip
# default: Initial integer value
# min: Minimum value
# max: Maximum value
# step: Step for increment in UI
# update: Function called on change

# Float Property
my_float: FloatProperty(
    name="Float Value",
    description="A simple float property",
    default=1.0,
    min=0.0,
    max=10.0,
    step=0.1,
    precision=3,
    update=None
)
# Options:
# name: UI label
# description: Tooltip
# default: Initial value
# min, max: Clamp values
# step: Step in UI sliders
# precision: Decimal places
# update: Function called when value changes

# String Property
my_string: StringProperty(
    name="Text",
    description="A string property",
    default="Hello",
    maxlen=1024,
    subtype='NONE',
    update=None
)
# Options:
# name: UI label
# description: Tooltip
# default: Initial string
# maxlen: Maximum string length
# subtype: 'NONE', 'FILE_PATH', 'DIR_PATH', 'PASSWORD', etc.
# update: Function called when value changes

# Enum Property
my_enum: EnumProperty(
    name="Options",
    description="Choose one option",
    items=[
        ('OPT_A', "Option A", "Description of option A"),
        ('OPT_B', "Option B", "Description of option B"),
        ('OPT_C', "Option C", "Description of option C")
    ],
    default='OPT_A',
    update=None
)
# Options:
# name: UI label
# description: Tooltip
# items: List of tuples (identifier, name, description)
# default: Default selected identifier
# update: Function called when value changes

# Pointer Property (link to Blender data)
my_pointer: PointerProperty(
    name="Target Object",
    description="Select another object",
    type=bpy.types.Object,
    poll=None,
    update=None
)
# Options:
# name: UI label
# description: Tooltip
# type: Blender type (Object, Material, Scene, etc.)
# poll: Function to filter selectable objects
# update: Function called on change

# Collection Property (list of properties)
my_collection: CollectionProperty(
    type=bpy.types.PropertyGroup
)
# Options:
# type: A PropertyGroup defining structure of each item

# Example PropertyGroup definition
class MyItem(bpy.types.PropertyGroup):
    name: StringProperty(name="Name")
    value: FloatProperty(name="Value")

# Register the PropertyGroup
bpy.utils.register_class(MyItem)
