# Error Reporting<br>

-------------------------------
 error Markers
 -------------------------------

<html><body>
<!--StartFragment--><html><head></head><body>
Report Type | When to Use
-- | --
{'INFO'} | Normal completion messages. "Operation successful", "Export complete".
{'WARNING'} | Something is unusual but not fatal. "No armature selected, using active one".
{'ERROR'} | The operator cannot finish. "No mesh found", "File not saved".
{'DEBUG'} | For internal debugging info (only shown if Blender is started with --debug).
{'OPERATOR'} | Rarely used — indicates operator-related info (Blender itself uses this).
{'PROPERTY'} | Rarely used — property validation errors.

</body></html><!--EndFragment-->
</body>
</html>