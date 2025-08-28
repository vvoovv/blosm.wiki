# JOSM Multipolygon Validation Tools

Two helper scripts for working with multipolygons in **JOSM**:

- [josm_complete_multipolygon_members.py](https://github.com/vvoovv/blosm/blob/release/script/josm_complete_multipolygon_members.py)  
  Downloads and adds missing members (inner/outer ways) of tagged multipolygon relations to the **current JOSM layer**.

- [josm_select_touching_polygons.py](https://github.com/vvoovv/blosm/blob/release/script/josm_select_touching_polygons.py)  
  Detects and selects inner rings that **touch each other** or **touch the outer ring**.

---

## Installation

### Requirements
- Python 3.8+  
- `requests` library:
  ```bash
  pip install requests
  ```
- A running [JOSM](https://josm.openstreetmap.de/) with **Remote Control** enabled:
  - JOSM → **Edit → Preferences → Remote Control**
  - Enable:
    - **Enable remote control**
    - **Load data from API**
    - **Change the selection**

### Get an input `.osm` file
You can use either source below:

1. **From JOSM**
   - **File → Download from OSM**, then **File → Save As…** (e.g., `myarea.osm`).

2. **From the Blosm Blender addon**
   - When importing with Blosm, an `.osm` file is written to the folder set in the option `Directory to store downloaded OpenStreetMap and terrain files` in the addon preferences.  
   - The file name corresponds to the **imported object’s name** in Blender.  
   - Locate that file and use it as the script input.

---

## Workflow

### Step 1 — Complete multipolygon members
Run the script to make sure all members of tagged multipolygons are present in your **current JOSM layer**.

```bash
python josm_complete_multipolygon_members.py --tag natural=wood --osm-file myarea.osm
```

After it finishes, your active JOSM layer should contain **complete multipolygons**.

---

### Step 2 — Save updated data
In JOSM, **save** the layer again (e.g., overwrite `myarea.osm`) so the file reflects the completed members.

---

### Step 3 — Detect touching polygons
Run the detector to find inner rings that share nodes with another inner or with the outer polygon, and select them in JOSM.

```bash
python josm_select_touching_polygons.py --tag natural=wood --osm-file /path/to/myarea.osm
```

JOSM will select the problematic inner ways (only objects present in the active layer can be selected).

---

### Step 4 — Fix in JOSM

One way to resolve the problem of touching polygons is to **detouch** them:

1. Select one of the affected polygons **together with the shared node**. Make sure nothing else is selected.
<img width="185" height="218" alt="image" src="https://github.com/user-attachments/assets/cabfad07-1b7c-46f6-afd2-f74965974e0b" />

2. Go to **Main menu → Tools → Disconnect node from way**.  
3. The selected polygon will get a new edges instead of 2 edges that shared the node in question.
<img width="152" height="187" alt="image" src="https://github.com/user-attachments/assets/4db8b986-bc7f-4e07-9678-0051f181e20c" />


4. Grab the **middle of this new edge** and drag it slightly back toward the position of the former shared node.  

→ This operation separates the polygons so they no longer share the same node.

---

## Summary (Quick Reference)

1. Complete members:
   ```bash
   python josm_complete_multipolygon_members.py --tag natural=wood --osm-file myarea.osm
   ```
2. Save the layer in JOSM.  
3. Detect touching inners:
   ```bash
   python josm_select_touching_polygons.py --tag natural=wood --osm-file myarea.osm
   ```
4. Fix by detouching
