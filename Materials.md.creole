<b>Materials & Shading (bpy.data.materials & bpy.data.textures)</b><br>
<i style="font-size: smaller;">Access and create materials, textures, and images for Blender objects.</i><br><br>

# Materials<br>
bpy.data.materials &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Access all materials in the file</i><br>
bpy.data.materials.new(name) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create a new material with the given name</i><br><br>

# Material assignment<br>
obj.data.materials.append(mat) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Assign a material to an object</i><br>
obj.data.materials[0] &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Access the first material slot of an object</i><br><br>

# Textures<br>
bpy.data.textures &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Access all textures</i><br>
bpy.data.textures.new(name, type='IMAGE') &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create a new texture of specified type</i><br><br>

# Images<br>
bpy.data.images &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Access all images</i><br>
bpy.data.images.load(filepath) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Load an image from disk</i><br>
bpy.data.images.new(name, width, height) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create a new blank image</i><br><br>

# Example usage<br>
mat = bpy.data.materials.new("MyMaterial")<br>
obj.data.materials.append(mat)<br>
img = bpy.data.images.load("/path/to/image.png")<br>
tex = bpy.data.textures.new("MyTexture", type='IMAGE')<br>
tex.image = img<br>
