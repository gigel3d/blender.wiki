Blender Code Snippets

### **Rename selected objects**
```
import bpy

# Rename selected objects
for obj in bpy.context.selected_objects:
    obj.name = obj.name.replace("ap_ruins", "rpgpp_dr")
    name = bpy.context.active_object.name
    
    if obj.type == 'MESH':
        obj.data.name = obj.name
```