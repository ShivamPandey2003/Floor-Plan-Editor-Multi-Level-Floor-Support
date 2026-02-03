# Floor Plan Editor – Multi-Level Floor Support

The Floor Plan Editor (FPE) enables users to design and manage conference floor layouts. The system allows users to place booths at specific coordinates within a floor plan. The platform now supports multi-level floor planning for buildings with multiple floors.

## Purpose architecture
### Data model
```json
    {
        "id": "uuid()",
        "Floors-info": {
           "${name}": { 
                "id": "uuid()",
                "name": "string",
                "plan": Shape[]
            }
        }
    }
```

### Admin side
The Floor Plan Editor displays an Add Floor button that allows the admin to create additional floors. When the admin clicks this button, the system adds a new floor and shows it in a sidebar panel. The sidebar lists the floor number, and the main panel displays the corresponding floor plan image. When the admin selects a floor and clicks Edit, the system loads the selected floor into the editor and enables layout modification.

```sh
+----------------------------------------------------+
|  Floor Plan Editor                                 |
+----------------------------------------------------+
| [ + Add Floor ]                                    |
+-------------+--------------------------------------+
|  Floors     |                                      |
|-------------|                                      |
|  Floor 1    |         [ Floor Plan Canvas ]        |
|  Floor 2    |          (Image / Grid Area)         |
|  Floor 3    |                                      |
|             |        [ Cart A ]   [ Cart B ]       |
|             |                                      |
|             |                                      |
+-------------+--------------------------------------+
| [ Edit Floor ]   [ Save Layout ]                   |
+----------------------------------------------------+
```

### Client/User side
The client interface provides a floor-level selector. When the user selects a floor, the application loads and displays the associated floor plan.

```sh
+-----------------------------------+
|  Select Floor: [ Floor 1 ▼ ]      |
+-----------------------------------+
|                                   |
|   [ Floor Plan Canvas ]           |
|                                   |
|   [ Cart A ]   [ Cart B ]         |
|                                   |
+-----------------------------------+
```

## Why this architecture?
- We added this feature to support real-world venues that contain multiple floors. It allows admins to design complete building layouts and lets users navigate floors easily, which improves usability and scalability.
- We use the same data model for both POST and GET requests.
- This design simplifies implementation.
