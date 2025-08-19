# 🔑 Core Data Access (`bpy.data` & `bpy.context`)

Access objects, datablocks, and scene data in Blender.

```python
bpy.data.objects                     # Access objects by name or type
bpy.data.meshes, bpy.data.armatures  # Get datablocks
bpy.context.object                    # The active object
bpy.context.selected_objects          # All selected objects
bpy.context.scene                     # Current scene

---

### 3️⃣ `Operators.md` — Operators
```markdown
# ⚡ Operators (`bpy.ops`)

Common operations in Blender:

```python
bpy.ops.object.mode_set(mode='EDIT')      # Switch modes
bpy.ops.object.select_all(action='SELECT')/ 'DESELECT'
bpy.ops.object.duplicate()                # Duplicate objects
bpy.ops.object.delete()                   # Delete selected objects
bpy.ops.mesh.primitive_cube_add()         # Add geometry
bpy.ops.transform.translate()/rotate()/resize()   # Transform objects


---

### 4️⃣ `Properties.md` — Properties & Attributes
```markdown
# 🛠 Properties & Attributes

Access transform, mesh, and rigging properties (Where obj = objectdata - eg: obj = bpy.data.objects['Cube'] ):

```python
obj.location, obj.rotation_euler, obj.scale  # Transform properties
obj.data                                    # Underlying data (mesh/armature)
obj.modifiers                               # Add/remove modifiers
obj.constraints                             # Add/remove constraints
mesh.vertices, mesh.edges, mesh.polygons   # Mesh data access
bone.matrix / pose_bone.constraints        # Armature & rigging details


---

### 7️⃣ `TextUI.md` — Text / UI
```markdown
# 📑 Text & UI

## Text Datablocks
```python
bpy.data.texts.new("Notes")       # Create new text block
text.write("Hello Blender!")      # Write content
text.clear()                       # Clear all content
text.as_string()                   # Get content as string
bpy.data.texts                     # Access all text datablocks
t.name                             # Name of a text datablock

```markdown
## Operator Feedback
```python
self.report({'INFO'}, "Done!")       # Info message
self.report({'WARNING'}, "Careful!") # Warning
self.report({'ERROR'}, "Something failed")  # Error
