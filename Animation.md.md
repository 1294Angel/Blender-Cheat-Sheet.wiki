# Animation (bpy.data, bpy.context, bpy.types) 




Access and manipulate animation data, keyframes, actions, drivers, and NLA strips in Blender.

 -------------------------------
 Accessing animation data
 -------------------------------
```python
obj.animation_data #Access animation data for an object
obj.animation_data_create() #Create animation data if it doesn't exist
obj.animation_data_clear() #Remove all animation data from object
```
 -------------------------------
 Actions
 -------------------------------
```python
obj.animation_data.action #Access current action
obj.animation_data.action = #Assign an action to the object  
bpy.data.actions.new(name="ActionName") #Create a new action  
bpy.data.actions.remove(action) #Delete an action  
```
 -------------------------------
 F-Curves
 -------------------------------
```python
action.fcurves #Collection of F-curves in an action  
fc = action.fcurves.new(data_path="", index=0) #
Add a new F-curve
&data_path: property path (e.g., "location", "rotation_euler")
&index: component index for vector properties (x=0, y=1, z=2)
  

fc.keyframe_points #List of keyframe points on an F-curve  
kp = fc.keyframe_points.insert(frame=0, value=0.0) #
Insert a keyframe point
&frame: frame number
&value: property value
  
fc.keyframe_points.remove(kp) #Remove a keyframe point  

```
 -------------------------------
 Keyframe Insertion and Deletion
 -------------------------------
```python
obj.keyframe_insert(data_path="", frame=0) #Insert keyframe for a property  
obj.keyframe_delete(data_path="", frame=0) #Delete keyframe for a property  

# Keyframe point properties
kp.co #(frame, value) coordinates of keyframe  
kp.handle_left, kp.handle_right #Bezier handles  
kp.interpolation = 'LINEAR' #
Set interpolation type
&Options: 'CONSTANT', 'LINEAR', 'BEZIER', 'SINE', 'QUAD', 'CUBIC', 'QUART', 'QUINT', 'EXPO', 'CIRC', 'BACK', 'BOUNCE', 'ELASTIC'
  
kp.easing = 'AUTO' #
Set easing type
&Options: 'AUTO', 'EASE_IN', 'EASE_OUT', 'EASE_IN_OUT'
  
kp.handle_left_type = 'AUTO'
kp.handle_right_type = 'AUTO' #
Handle type options:
&'FREE', 'VECTOR', 'ALIGNED', 'AUTO', 'AUTO_CLAMPED'
  

```
 -------------------------------
 Drivers
 -------------------------------
```python
fc.driver_add(data_path="", index=0) #Add driver to property  
fc.driver_remove(data_path="", index=0) #Remove driver  
driver = obj.driver_add("location", 0).driver #Access driver object  

```
 -------------------------------
 Baking Animations
 -------------------------------
```python
bpy.ops.nla.bake(frame_start=1, frame_end=250,
only_selected=True,
visual_keying=True,
clear_constraints=True,
use_current_action=True) #
Bake animations
&frame_start/frame_end: frame range
&only_selected: only selected objects
&visual_keying: bake evaluated transforms
&clear_constraints: remove constraints after bake
&use_current_action: bake into active action
  

```
 -------------------------------
 Auto Keyframe
 -------------------------------
```python
bpy.context.scene.tool_settings.use_keyframe_insert_auto = True #Enable/disable auto keyframe insertion  

```
 -------------------------------
 Anim Chanels
 -------------------------------
```python
obj.animation_data.action.fcurves #Access all animated channels  
obj.animation_data.action.fcurves.find(data_path="", index=0) #Find F-curve by property  

```
 -------------------------------
 NLA Strips
 -------------------------------
```python
track = obj.animation_data.nla_tracks.new() #Create a new NLA track  
track.strips.new(name="Strip", start=1, action=action) #Add strip to track  
track.strips.remove(track.strips[0]) #Remove NLA strip  
```