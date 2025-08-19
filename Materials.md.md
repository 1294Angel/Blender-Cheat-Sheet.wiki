
```
 -------------------------------
 Materials
 -------------------------------
```python
bpy.data.materials                          # Access all materials in the file
bpy.data.materials.new(name)                 # Create a new material with the given name

```
 -------------------------------
 Material assignment
 -------------------------------
```python
obj.data.materials.append(mat)               # Assign a material to an object
obj.data.materials[0]                        # Access the first material slot of an object

```
 -------------------------------
 Textures
 -------------------------------
```python
bpy.data.textures                            # Access all textures
bpy.data.textures.new(name, type='IMAGE')    # Create a new texture of specified type

```
 -------------------------------
 Images
 -------------------------------
```python
bpy.data.images                              # Access all images
bpy.data.images.load(filepath)               # Load an image from disk
bpy.data.images.new(name, width, height)    # Create a new blank image

```
 -------------------------------
 Example usage
 -------------------------------
```python
mat = bpy.data.materials.new("MyMaterial")
obj.data.materials.append(mat)
img = bpy.data.images.load("/path/to/image.png")
tex = bpy.data.textures.new("MyTexture", type='IMAGE')
tex.image = img
