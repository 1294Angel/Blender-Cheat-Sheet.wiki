# Menus<br>

Any universalElement can be swapped for anything in the comment attached, eg universalElement.label can be used in a row.label, layout.label, box.label

## Typicals

 -------------------------------
 Label
 -------------------------------

```python
# Display static text or labels in the UI
universalElement.label( # Can be called on layout, row, column, box, pie slice
    text="",          # The text displayed in the label
    icon='NONE',      # Icon displayed alongside the text
    translate=True,   # Whether the text should be translated (i18n)
    icon_value=0      # Icon ID value for custom icons
)
```

 -------------------------------
 Prop
 -------------------------------
```python
# Display a property of a Blender data-block with automatic widget
# Can be used for booleans, numbers, strings, enums, vectors, arrays, etc.
universalElement.prop(         # Can be called on layout, row, column, box, pie slice
    data=bpy.context.object,   # RNA data object owning the property
    property="name",           # Name of the property to display
    text="",                   # Override the label text
    icon='NONE',               # Icon to display alongside property
    index=-1,                  # Index for array properties
    slider=False,              # Force slider display for numeric properties
    expand=False,              # Expand boolean or enum properties into multiple widgets
    emboss=True,               # Whether the widget has embossing (button-like)
    toggle=False,              # Toggle display for boolean properties
    icon_only=False,           # Display only the icon without text
    event=False,               # Respond to events (internal)
    full_event=False,          # Respond to all events (internal)
    icon_value=0               # Icon ID value for custom icons
)

```

 -------------------------------
 Operator
 -------------------------------
```python
# Display a button that executes an operator
universalElement.operator( # Can be called on layout, row, column, box, pie slice
    operator="",         # Identifier of the operator to call, e.g., "wm.save_mainfile"
    text="",             # Label text for the button
    icon='NONE',         # Icon to display next to the text
    emboss=True,         # Whether the button has a 3D style (default True)
    depress=False,       # Show the button as pressed (toggle style)
    toggle=False,        # Display button as a toggle if operator supports it
    icon_value=0         # Custom icon ID if using custom icons
)

```

 -------------------------------
 Row
 -------------------------------
```python


# Display a row container for horizontal layout
universalElement.row( # Create a horizontal container for widgets; # Can be called on layout, column, box
    align=False,        # Align children widgets to equal size
    heading=False,      # Mark as heading style (internal)
    scale_x=1.0,        # Scale row in X direction
    scale_y=1.0,        # Scale row in Y direction
    align_x=False,      # Align children horizontally (legacy)
    align_y=False       # Align children vertically (legacy)
)
```

 -------------------------------
 Column
 -------------------------------
```python
# Display a column container for vertical layout
universalElement.column( # Create a vertical container for widgets; # Can be called on layout, row, box
    align=False,        # Align children widgets to equal size
    heading=False,      # Mark as heading style (internal)
    scale_x=1.0,        # Scale column in X direction
    scale_y=1.0         # Scale column in Y direction
)
```

 -------------------------------
 Box
 -------------------------------
```python
# Display a boxed container for grouping
universalElement.box( # Create a boxed container with border; # Can be called on layout, row, column
)
```

 -------------------------------
 Split
 -------------------------------
```python
# Display a split layout container
universalElement.split( # Divide space horizontally/vertically; # Can be called on layout, row, column, box
    factor=0.5,        # Fraction of space taken by the first child
    align=False,       # Align children widgets to equal size
)
```

 -------------------------------
 Menu
 -------------------------------
```python
# Display a menu button
universalElement.menu( # Display a dropdown menu button; # Can be called on layout, row, column, box, pie slice
    menu="INFO_MT_mesh_add", # Name of the menu class to call
    text="",                 # Text label for the button
    icon='NONE'              # Icon displayed on the menu button
)
```
 -------------------------------
 Seperator
 -------------------------------
```python
# Display separator
universalElement.separator( # Insert a blank space between UI elements; # Can be called on layout, row, column, box, pie slice
    factor=0.5                    # Relative space size
)
```

## Templates
 -------------------------------
 Template List
 -------------------------------
```python
# Display a list of items (template_list)
universalElement.template_list( # Display a UI list; # Can be called on layout, row, column, box
    list_type_name="UI_UL_list", # Type of list (UIList class)
    list_id="",                  # ID string for the list
    data=bpy.context.scene,      # RNA data object containing the list
    property="objects",          # Property name containing the collection
    active_property="active_index", # Property name storing the active index
    rows=5,                      # Number of visible rows
    maxrows=0,                    # Max rows before scrolling
    type='DEFAULT'               # Display style ('DEFAULT', 'COMPACT', 'GRID')
)
```

 -------------------------------
 template ID
 -------------------------------
```python
# Display a template ID (link another datablock)
layout.template_ID( # Link or edit an ID property; # Can only be used on layout
    data=bpy.context.object,       # The RNA data object that owns the ID property
    property="active_material",    # Name of the ID property to edit
    new="material.new",            # Operator to create a new ID
    open="material.open",          # Operator to open the selected ID
    unlink="material.unlink"       # Operator to unlink the current ID
)
```

 -------------------------------
 Template Running Jobs
 -------------------------------
```python
# Display template_running_jobs
universalElement.template_running_jobs( # Show running background jobs; # Can be called on layout, row, column, box
    data=bpy.context.window_manager, # RNA object containing jobs
    property="jobs"                  # Property name storing job collection
)
```

 -------------------------------
 Template Image
 -------------------------------
```python
# Display template_image
universalElement.template_image( # Show an image preview; # Can be called on layout, row, column, box
    data=bpy.context.object,      # RNA object with image property
    property="active_material",   # Image property name
    compact=False,                # Compact layout style
    hide_buttons=False            # Hide extra image buttons
)
```
 -------------------------------
 Template ID
 -------------------------------

```python
# Display a template for an ID property (linking to another datablock)
# Can only be used on layout (not row/column/box)
layout.template_ID( # Display and edit a linked data-block
    data=bpy.context.object,       # The RNA data object that owns the ID property
    property="active_material",    # Name of the ID property to edit
    new="material.new",            # Operator to create a new ID
    open="material.open",          # Operator to open the selected ID
    unlink="material.unlink"       # Operator to unlink the current ID
)
```

## Pie Menus

 -------------------------------
 Pie Menu
 -------------------------------
```python
# Start a pie menu layout
universalElement.menu_pie( # Create a pie menu container; # Can only be used on layout
) 
# After calling menu_pie(), you can add buttons to these directions:
```

 -------------------------------
 Operator
 -------------------------------
```python
# Pie menu slices (must be added directly after menu_pie)
layout.operator(  # Only valid inside menu_pie(); not valid on row/box/column
    "object.select_all",      # Operator executed when slice is clicked
    text="Select All",        # Text shown on the slice
    icon='CHECKBOX_HLT'       # Icon shown on the slice
)
```

 -------------------------------
 Prop
 -------------------------------
```python
layout.prop(  # Only valid inside menu_pie(); not valid on row/box/column
    data=bpy.context.object,  # RNA data object to link to
    property="name",          # Property of the object
    text="Object Name"        # Label text for the slice
)

```

 -------------------------------
 Menu
 -------------------------------
```python
layout.menu(  # Only valid inside menu_pie(); calls another menu as a slice
    menu="OBJECT_MT_submenu",  # Submenu class
    text="Submenu",            # Text shown on the slice
    icon='NONE'                # Icon shown on the slice
)
```

 -------------------------------
 Seperator
 -------------------------------
```python
layout.separator(  # Only valid inside menu_pie(); adds blank space in slice
    factor=0.5                # Relative size of the separator
)
