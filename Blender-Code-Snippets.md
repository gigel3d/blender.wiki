### **Rename selected objects**
```
import bpy

for obj in bpy.context.selected_objects:
    obj.name = obj.name.replace("oldName", "newName")
    name = bpy.context.active_object.name
    
    if obj.type == 'MESH':
        obj.data.name = obj.name
```

### **Rename UVMap of selected objects**
```
import bpy

for obj in bpy.context.selected_objects :
    for uvmap in  obj.data.uv_layers :
        uvmap.name = "UVMap"
```