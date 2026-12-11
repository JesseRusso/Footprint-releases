# Footprint release notes

Newest first. Download installers from **Releases** on this repository's main page.

## 1.3.0 (next release, not published yet)

**Updates**
- Footprint can now update itself. With **Preferences → Updates** on (the default), it checks for a new version when it starts, downloads it in the background and installs it when you close Footprint, or straight away with **Restart now**. **Check now** checks on demand. Turn the option off to stay on your current version.

**Drawing**
- Dimensions run along their walls. Upright walls read top to bottom, and none read upside down.
- As in AreaSketch, the drawing direction decides where dimensions go: counter-clockwise puts them inside the walls, clockwise outside. Switch any time with **Dimensions inside**.
- While drawing, click one of the new area's dimensions to change that wall, then keep typing walls.
- Click an empty part of the drawing to stop drawing and clear the selection.
- An area started but left with no walls shows its name and an orange circle. Click it to start drawing, or press **Delete** (or right-click → **Delete Area**) to remove it.
- Dimension text sizes are larger: Small, Medium and Large are now 11, 13 and 15 px.
- New option: zoom to fit when the window is resized (Preferences → Auto-fit).

**Wall labels**
- Drag a wall label's line closer to or further from the walls; each wall's part moves on its own. Double-click a label to rename it.
- Label lines sit on the side opposite the dimensions, and swap with them.
- The line breaks around the label text so it reads clearly.
- Pick the wall label colour in Preferences.

**Labels**
- Clicking a suggested room label places it straight away (no Enter needed).

**Appearance**
- New **Appearance** section in Preferences: themes (Light, Cool grey, Warm, High contrast, Dark, Match Windows) and UI size (Small to Extra large). The drawing and saved pictures stay the same in every theme. With Dark, the window's title bar turns dark too.

**Saving and files**
- In the .txt, wall label rows now show their area's name in the Area Type column instead of "Wall".
- Excel: new option to fill a workbook's Import sheet only when the workbook is first created.

**Smaller fixes**
- The Area types screen is wider, so line types such as Dashed and Dotted show in full.
- The New area screen lists area types in two columns.
- The Preferences window no longer shows a sideways scroll bar when a folder path is long.

## 1.2.0

- Open .xml sketches from File Explorer (right-click → **Open with → Footprint**). Opening a second sketch uses the window that's already open.
