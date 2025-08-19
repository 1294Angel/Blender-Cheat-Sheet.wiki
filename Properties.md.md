# Properties<br>


 -------------------------------
 StringProperty Overview
 -------------------------------
 This property creates a string field in Blender with customizable UI behavior,
 default value, max length, and options like animatable or hidden.

```python
my_string: bpy.props.StringProperty(

    # -------------------------------
    # Basic Info
    # -------------------------------
    name="My String",                        # Display name in UI
    description="A string property example", # Tooltip
    default="Default Text",                  # Default value
    maxlen=1024,                             # Maximum string length

    # -------------------------------
    # Options
    # -------------------------------
    options={
        'HIDDEN', # Do not show in UI
        'SKIP_SAVE', # Do not save to .blend file
        'ANIMATABLE', # Can be keyframed
        'LIBRARY_EDITABLE', # Can be edited on linked library data
    },

    # -------------------------------
    # Subtype
    # -------------------------------
    # Controls how the UI presents the field:
    # 'NONE'      -> normal text field
    # 'FILE_PATH' -> file selector
    # 'DIR_PATH'  -> directory selector
    # 'PASSWORD'  -> hidden text field
    # 'COLOR'     -> string interpreted as color
    # 'EMAIL'     -> email input
    subtype='NONE',

    # -------------------------------
    # Callbacks
    # -------------------------------
    update=None,  # Function called when value changes
    get=None,     # Custom getter function
    set=None      # Custom setter function
)
```


 -------------------------------
 Integer Property Overview
 -------------------------------

 Represents an integer value with hard/soft limits, step increments,
 UI behavior options, and callbacks for updates and custom getter/setter.

```python
my_int: bpy.props.IntProperty(

    # -------------------------------
    # Basic Info
    # -------------------------------
    name="My Int",                          # Display name in UI
    description="An integer property example", # Tooltip
    default=10,                              # Default value
    min=-1000,                               # Hard minimum value
    max=1000,                                # Hard maximum value
    soft_min=0,                              # Soft minimum (UI slider lower bound)
    soft_max=100,                            # Soft maximum (UI slider upper bound)
    step=1,                                  # Step for UI buttons

    # -------------------------------
    # Subtype
    # -------------------------------
    # Controls how the UI presents the field:
    # 'NONE'        -> normal integer
    # 'PIXEL'       -> pixel count
    # 'UNSIGNED'    -> non-negative integer
    # 'PERCENTAGE'  -> displayed as percentage
    # 'FACTOR'      -> 0..1 slider
    # 'ANGLE'       -> interpreted as radians
    # 'TIME'        -> interpreted as seconds
    # 'DISTANCE'    -> distance units
    # 'COLOR'       -> interpreted as color component
    subtype='NONE',

    # -------------------------------
    # Options
    # -------------------------------
    options={
        'HIDDEN', # Do not show in UI
        'SKIP_SAVE', # Do not save to .blend file
        'ANIMATABLE', # Can be keyframed
        'LIBRARY_EDITABLE', # Can be edited on linked library data
    },

    # -------------------------------
    # Callbacks
    # -------------------------------
    update=None,                             # Function called when value changes
    get=None,                                # Custom getter function
    set=None                                 # Custom setter function
)
```

 -------------------------------
 Float Property Overview
 -------------------------------

Represents a floating-point value with hard/soft limits, step increments, precision,
UI behavior options, and callbacks for updates and custom getter/setter.

```python
my_float: bpy.props.FloatProperty(

    # -------------------------------
    # Basic Info
    # -------------------------------
    name="My Float",                          # Display name in UI
    description="A float property example",   # Tooltip
    default=0.5,                              # Default value
    min=-1000.0,                              # Hard minimum value
    max=1000.0,                               # Hard maximum value
    soft_min=0.0,                             # Soft slider minimum
    soft_max=1.0,                             # Soft slider maximum
    step=1,                                   # Step for UI buttons
    precision=3,                              # Number of decimal places in UI

    # -------------------------------
    # Subtype
    # -------------------------------
    # Controls how the UI presents the field:
    # 'NONE'        -> normal float
    # 'FACTOR'      -> 0..1 slider
    # 'ANGLE'       -> interpreted as radians
    # 'TIME'        -> interpreted as seconds
    # 'DISTANCE'    -> distance units
    # 'PERCENTAGE'  -> displayed as percentage
    # 'PIXEL'       -> pixel count
    # 'COLOR'       -> interpreted as color component
    subtype='NONE',

    # -------------------------------
    # Options
    # -------------------------------
    options={
        'HIDDEN', # Do not show in UI
        'SKIP_SAVE', # Do not save to .blend file
        'ANIMATABLE', # Can be keyframed
        'LIBRARY_EDITABLE', # Can be edited on linked library data
    },

    # -------------------------------
    # Callbacks
    # -------------------------------
    update=None,                             # Function called when value changes
    get=None,                                # Custom getter function
    set=None                                 # Custom setter function
)
```

 -------------------------------
 Bool Property Overview
 -------------------------------

Represents a boolean value (True/False) with UI display options
and optional callbacks for updates and custom getter/setter.

```python
my_bool: bpy.props.BoolProperty(

    # -------------------------------
    # Basic Info
    # -------------------------------
    name="My Bool",                           # Display name in UI
    description="A boolean property example", # Tooltip
    default=False,                             # Default value

    # -------------------------------
    # Options
    # -------------------------------
    options={
        'HIDDEN', # Do not show in UI
        'SKIP_SAVE', # Do not save to .blend file
        'ANIMATABLE', # Can be keyframed
        'LIBRARY_EDITABLE', # Can be edited on linked library data
    },

    # -------------------------------
    # Callbacks
    # -------------------------------
    update=None,                              # Function called when value changes
    get=None,                                 # Custom getter function
    set=None                                  # Custom setter function
)
```

 -------------------------------
 Enum Property Overview
 -------------------------------

Represents a value selected from a predefined list of options,
with display names, descriptions, and callbacks.

```python
my_enum: bpy.props.EnumProperty(

    # -------------------------------
    # Basic Info
    # -------------------------------
    name="My Enum",                           # Display name in UI
    description="An enum property example",   # Tooltip
    default='OPTION_A',                        # Default value

    # -------------------------------
    # Items
    # -------------------------------
    # List of tuples: (identifier, name, description)
    items=[
        ('OPTION_A', "Option A", "First option"),
        ('OPTION_B', "Option B", "Second option"),
        ('OPTION_C', "Option C", "Third option"),
    ],

    # -------------------------------
    # Options
    # -------------------------------
    options={
        'HIDDEN', # Do not show in UI
        'SKIP_SAVE', # Do not save to .blend file
        'ANIMATABLE', # Can be keyframed
        'LIBRARY_EDITABLE', # Can be edited on linked library data
    },

    # -------------------------------
    # Callbacks
    # -------------------------------
    update=None,
    get=None,
    set=None
)
```


 -------------------------------
 Pointer Property Overview
 -------------------------------

References another Blender data block (like Object, Scene, or Material),
with UI display options and callbacks.

```python
my_pointer: bpy.props.PointerProperty(

    # -------------------------------
    # Basic Info
    # -------------------------------
    name="My Pointer",                        # Display name in UI
    description="A pointer property example", # Tooltip
    type=bpy.types.Object,                     # Target Blender type

    # -------------------------------
    # Options
    # -------------------------------
    options={
        'HIDDEN', # Do not show in UI
        'SKIP_SAVE', # Do not save to .blend file
        'LIBRARY_EDITABLE', # Can be edited on linked library data
    },

    # -------------------------------
    # Callbacks
    # -------------------------------
    update=None,
    get=None,
    set=None
)
```

 -------------------------------
 CollectionProperty Overview
 -------------------------------

Represents a list of other data blocks or custom structures,
with UI options and optional callbacks.

```python
my_collection: bpy.props.CollectionProperty(

    # -------------------------------
    # Basic Info
    # -------------------------------
    name="My Collection",                        # Display name in UI
    description="A collection property example", # Tooltip
    type=bpy.types.PropertyGroup,                # Type of items stored

    # -------------------------------
    # Options
    # -------------------------------
    options={
        'HIDDEN', # Do not show in UI
        'SKIP_SAVE', # Do not save to .blend file
        'LIBRARY_EDITABLE', # Can be edited on linked library data
    },

    # -------------------------------
    # Callbacks
    # -------------------------------
    update=None,
    get=None,
    set=None
)
```

 -------------------------------
 Float Vector Property Overview
 -------------------------------

Represents a vector of floats (e.g., coordinates, RGB values) with optional
size, min/max limits, step, UI subtype, and callbacks.

```python
my_float_vector: bpy.props.FloatVectorProperty(

    # -------------------------------
    # Basic Info
    # -------------------------------
    name="My Float Vector",                     # Display name in UI
    description="A float vector property example", # Tooltip
    default=(0.0, 0.0, 0.0),                   # Default value
    size=3,                                     # Number of elements
    min=-1000.0,                                # Hard minimum for all elements
    max=1000.0,                                 # Hard maximum for all elements
    soft_min=0.0,                               # Soft slider minimum
    soft_max=1.0,                               # Soft slider maximum
    step=1,                                     # Step for UI buttons
    precision=3,                                # Decimal places displayed

    # -------------------------------
    # Subtype
    # -------------------------------
    # Controls UI presentation:
    # 'NONE'      -> plain vector
    # 'COLOR'     -> color picker
    # 'TRANSLATION' -> XYZ translation vector
    # 'DIRECTION' -> unit vector
    # 'VELOCITY'  -> velocity vector
    subtype='NONE',

    # -------------------------------
    # Options
    # -------------------------------
    options={
        'HIDDEN', # Do not show in UI
        'SKIP_SAVE', # Do not save to .blend file
        'ANIMATABLE', # Can be keyframed
        'LIBRARY_EDITABLE', # Can be edited on linked library data
    },

    # -------------------------------
    # Callbacks
    # -------------------------------
    update=None,
    get=None,
    set=None
)

```

 -------------------------------
 Int Vector Property Overview
 -------------------------------

Represents a vector of integers with optional size, min/max limits, step,
UI subtype, and callbacks.

```python
my_int_vector: bpy.props.IntVectorProperty(

    # -------------------------------
    # Basic Info
    # -------------------------------
    name="My Int Vector",                       # Display name in UI
    description="An integer vector property example", # Tooltip
    default=(0, 0, 0),                          # Default value
    size=3,                                     # Number of elements
    min=-1000,                                  # Hard minimum
    max=1000,                                   # Hard maximum
    soft_min=0,                                 # Soft slider minimum
    soft_max=100,                               # Soft slider maximum
    step=1,                                     # Step for UI buttons

    # -------------------------------
    # Subtype
    # -------------------------------
    # Controls UI presentation:
    # 'NONE'      -> plain integer vector
    # 'COLOR'     -> interpreted as color components
    subtype='NONE',

    # -------------------------------
    # Options
    # -------------------------------
    options={
        'HIDDEN', # Do not show in UI
        'SKIP_SAVE', # Do not save to .blend file
        'ANIMATABLE', # Can be keyframed
        'LIBRARY_EDITABLE', # Can be edited on linked library data
    },

    # -------------------------------
    # Callbacks
    # -------------------------------
    update=None,
    get=None,
    set=None
)
```
