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
<img width="150" height="177" alt="image" src="https://github.com/user-attachments/assets/41a9d1e2-2e8b-4e91-b59a-1e6dc4d25ecd" />

2. Go to **Main menu → Tools → Disconnect node from way**.  
3. The selected polygon will get a new edges instead of 2 edges that shared the node in question.
<img width="152" height="187" alt="image" src="https://github.com/user-attachments/assets/4db8b986-bc7f-4e07-9678-0051f181e20c" />


4. Grab the **middle of this new edge** and drag it slightly back toward the position of the former shared node.  

→ This operation separates the polygons so they no longer share the same node.

5. In JOSM, **save** the layer again (e.g., overwrite `myarea.osm`).

6. Run the script `josm_select_touching_polygons.py`again to select remaining touching polygons.

### Step 5 — Upload fixes to OpenStreetMap

1. After making and validating your changes, go to **File → Upload data**.  
2. Enter a clear changeset comment describing your fix (e.g., *“Detouched inner polygons in multipolygon forest relation”*).  
3. Upload the changes to the OSM database.  

⚠️ **Warning:** If someone else has edited the same area since you downloaded it, you may encounter **upload conflicts**. In that case, JOSM will prompt you to resolve the conflicts manually before the upload can proceed.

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

5. Upload your fix back to the OSM database
