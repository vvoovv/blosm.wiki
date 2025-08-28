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
- **Detouch** polygons by moving vertices so inners no longer share nodes with other inners or the outer ring.  
- **Merge** polygons if they actually represent one feature (select both ways → **Tools → Combine Way**).  
- Run JOSM **Validation** (`Shift+V`) to confirm the geometry is clean.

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
4. Fix by detouching or merging; validate in JOSM.
