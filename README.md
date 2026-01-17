# B_Marker Man
> Complete marker workflow toolkit for Blender with collection binding, color tagging, groups, notes, segments, and batch rendering.

![Blender](https://img.shields.io/badge/Blender-5.0+-orange)
![License](https://img.shields.io/badge/License-GPL--3.0-blue)
![Version](https://img.shields.io/badge/Version-1.0.0-green)

---

## Description

Advanced Marker Tools transforms Blender's timeline markers into a powerful production management system. Organize markers with color tags and groups, attach notes for collaboration, bind collections for automatic visibility switching, visualize segment durations, and batch render marker-defined regions.

All features integrate seamlessly across **Dope Sheet**, **Graph Editor**, **NLA Editor**, and **Video Sequence Editor**.

---

## Main Features

| Feature | Description |
|---------|-------------|
| **Collection Binding** | Bind collections to markers for automatic visibility switching during playback |
| **Color Tags** | Assign colors to markers with visual indicators and fill regions |
| **Marker Groups** | Organize markers into named groups with lock/hide controls |
| **Marker Notes** | Attach text notes to markers for comments and reference |
| **Duration Segments** | Display duration between markers in frames, seconds, or timecode |
| **Batch Render** | Define render regions from markers and render all sequentially |
| **Import/Export** | Full JSON export/import of all marker data |

---

## Usage

### Accessing the Panel
Open any timeline editor → **Sidebar (N key)** → **"B_Maker Man"** tab

### Collection Binding
1. Select collections in the Outliner
2. Select markers in the timeline
3. Click **"Bind Collections to Markers"**
4. During playback, bound collections will auto-show/hide

### Color Tags
1. Create tags with **"Create 8 Default Tags"** or **"Add Custom Tag"**
2. Select markers in timeline
3. Click **"Assign Active Color to Selected"**
4. Enable **"Fill Between Markers"** for region coloring

### Marker Groups
1. Click **"Add New Group"**
2. Use **"+"** button to add markers at current frame
3. Toggle **lock 🔒** to prevent marker movement
4. Toggle **visibility 👁** to show/hide group markers

### Marker Notes
1. Select a marker or go to marker frame
2. Click the **pencil ✏️** icon to add/edit note
3. Notes auto-display when marker is selected

### Duration Segments
1. Enable the checkbox in **"Marker Segments"** panel header
2. Choose format: **Frames**, **Seconds**, or **Timecode**

### Batch Render
1. Select 2+ markers
2. Click **"+"** to add render region
3. Set output path
4. Click **"Render All Regions"**

### Import/Export
- **Export**: File → Export → Markers (.json)
- **Import**: File → Import → Markers (.json)
- Choose which features to include (tags, groups, bindings, notes, render regions)

---

## Requirements

- Blender 5.0 or higher

---

## License

GPL-3.0 License - See [LICENSE](LICENSE) for details.

