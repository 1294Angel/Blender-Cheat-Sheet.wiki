# Warnings
```python
# Informational message
self.report({'INFO'}, "Operation completed successfully")
# → Displays a blue info message in the status bar or operator feedback

# Warning message
self.report({'WARNING'}, "Check your selection!")
# → Displays a yellow warning, alerts the user of potential issues

# Error message
self.report({'ERROR'}, "Operation failed!")
# → Displays a red error, usually halts operation
```