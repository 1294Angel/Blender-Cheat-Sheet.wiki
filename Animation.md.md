<b>Animation (bpy.data, bpy.context, bpy.types)</b><br>
<i style="font-size: smaller;">Access and manipulate animation data, keyframes, actions, drivers, and NLA strips in Blender.</i><br><br>

# Accessing animation data<br>
obj.animation_data &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Access animation data for an object</i><br>
obj.animation_data_create() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create animation data if it doesn't exist</i><br>
obj.animation_data_clear() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Remove all animation data from object</i><br><br>

# Actions<br>
obj.animation_data.action &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Access current action</i><br>
obj.animation_data.action = action &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Assign an action to the object</i><br>
bpy.data.actions.new(name="ActionName") &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create a new action</i><br>
bpy.data.actions.remove(action) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Delete an action</i><br><br>

# F-Curves<br>
action.fcurves &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Collection of F-curves in an action</i><br>
fc = action.fcurves.new(data_path="", index=0) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">
Add a new F-curve<br>
&emsp;&bull; data_path: property path (e.g., "location", "rotation_euler")<br>
&emsp;&bull; index: component index for vector properties (x=0, y=1, z=2)
</i><br><br>

fc.keyframe_points &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">List of keyframe points on an F-curve</i><br>
kp = fc.keyframe_points.insert(frame=0, value=0.0) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">
Insert a keyframe point<br>
&emsp;&bull; frame: frame number<br>
&emsp;&bull; value: property value
</i><br>
fc.keyframe_points.remove(kp) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Remove a keyframe point</i><br><br>

# Keyframe insertion and deletion (shorthand)<br>
obj.keyframe_insert(data_path="", frame=0) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Insert keyframe for a property</i><br>
obj.keyframe_delete(data_path="", frame=0) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Delete keyframe for a property</i><br><br>

# Keyframe point properties<br>
kp.co &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">(frame, value) coordinates of keyframe</i><br>
kp.handle_left, kp.handle_right &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Bezier handles</i><br>
kp.interpolation = 'LINEAR' &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">
Set interpolation type<br>
&emsp;&bull; Options: 'CONSTANT', 'LINEAR', 'BEZIER', 'SINE', 'QUAD', 'CUBIC', 'QUART', 'QUINT', 'EXPO', 'CIRC', 'BACK', 'BOUNCE', 'ELASTIC'
</i><br>
kp.easing = 'AUTO' &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">
Set easing type<br>
&emsp;&bull; Options: 'AUTO', 'EASE_IN', 'EASE_OUT', 'EASE_IN_OUT'
</i><br>
kp.handle_left_type = 'AUTO'<br>
kp.handle_right_type = 'AUTO' &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">
Handle type options:<br>
&emsp;&bull; 'FREE', 'VECTOR', 'ALIGNED', 'AUTO', 'AUTO_CLAMPED'
</i><br><br>

# Drivers<br>
fc.driver_add(data_path="", index=0) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add driver to property</i><br>
fc.driver_remove(data_path="", index=0) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Remove driver</i><br>
driver = obj.driver_add("location", 0).driver &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Access driver object</i><br><br>

# Baking animations<br>
bpy.ops.nla.bake(frame_start=1, frame_end=250,<br>
&nbsp;&nbsp;&nbsp;&nbsp;only_selected=True,<br>
&nbsp;&nbsp;&nbsp;&nbsp;visual_keying=True,<br>
&nbsp;&nbsp;&nbsp;&nbsp;clear_constraints=True,<br>
&nbsp;&nbsp;&nbsp;&nbsp;use_current_action=True) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">
Bake animations<br>
&emsp;&bull; frame_start/frame_end: frame range<br>
&emsp;&bull; only_selected: only selected objects<br>
&emsp;&bull; visual_keying: bake evaluated transforms<br>
&emsp;&bull; clear_constraints: remove constraints after bake<br>
&emsp;&bull; use_current_action: bake into active action
</i><br><br>

# Auto keyframing<br>
bpy.context.scene.tool_settings.use_keyframe_insert_auto = True &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Enable/disable auto keyframe insertion</i><br><br>

# Animation channels<br>
obj.animation_data.action.fcurves &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Access all animated channels</i><br>
obj.animation_data.action.fcurves.find(data_path="", index=0) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Find F-curve by property</i><br><br>

# NLA (Non-Linear Animation) strips<br>
track = obj.animation_data.nla_tracks.new() &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Create a new NLA track</i><br>
track.strips.new(name="Strip", start=1, action=action) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Add strip to track</i><br>
track.strips.remove(track.strips[0]) &nbsp;&nbsp;&nbsp;<i style="font-size: smaller;">Remove NLA strip</i><br>
