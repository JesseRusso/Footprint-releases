# Footprint release notes

Newest first. Download installers from **Releases** on this repository's main page.

## 1.0.1

- **Preferences → Updates:** the "Check for updates when Footprint starts" checkbox now shows. In 1.0.0 its long label squeezed the box out of view (the option was on, just hidden). Long option text in Preferences now wraps instead of being cut off.
- The user guide is updated.

## 1.0.0

The first release of Footprint, a Windows app for sketching floor-plan areas that reads and writes AreaSketch files.

**Sketches and files**
- Opens and saves AreaSketch sketches (.xml). Saving also writes the matching .txt area summary and a PNG picture beside the sketch.
- Open sketches straight from File Explorer (right-click → **Open with → Footprint**).
- Wall label rows in the .txt show their area's name in the Area Type column.
- Optional Excel step: after saving, copy the .txt summary into a workbook's Import sheet, every time or only when the workbook is first created.
- Unsaved work is kept as a backup and offered back next time Footprint opens.

**Drawing**
- Type walls as a length and an arrow key, or as compass directions, bearings, turns, feet and inches, or arithmetic. Curved walls too.
- Click a dimension to change that wall's length, including while you're still drawing the area.
- Dimensions run along their walls (upright ones read top to bottom). As in AreaSketch, drawing counter-clockwise puts them inside the walls and clockwise outside; switch any time with **Dimensions inside**.
- An area started but left with no walls shows its name and an orange circle; click it to draw, or press **Delete** to remove it.
- Snap grid, zoom to fit (also when the window is resized), move, rotate, flip and layer areas.

**Labels**
- Room labels with suggestions from your own list; clicking a suggestion places it.
- Wall labels name a run of walls and show its total length. Drag the line closer or further, each wall's part on its own; double-click to rename; pick their colour in Preferences.

**Area types**
- Your own list of area types with their counting rules, line and fill styles. Import them from an AreaSketchConfig.xml.

**Appearance**
- Themes (Light, Cool grey, Warm, High contrast, Dark, Match Windows) and UI sizes. The drawing and saved pictures look the same in every theme.

**Updates**
- Footprint updates itself from this page: it checks when it starts, downloads in the background and installs when you close it (or straight away with **Restart now**). Turn this off in **Preferences → Updates**, or use **Check now**.
