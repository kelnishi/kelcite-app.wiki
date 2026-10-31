# Import and Export

**Goal:** bring models, SVGs and images into a scene at the right size, and write the result to a file a slicer or another app can read.

A model's size depends on what one number in its file means. Some formats say (3MF, STEP), and some do not (STL, OBJ, PLY). Kelcite reads each file in the unit it declares, or in a unit you set for files without one, so an imported part lands at its real size.

## Prerequisites

- A scene open in Kelcite. See [[Workflow-Getting-Started]].
- For STEP files, the **STEP Import** optional download (see below).

## Supported formats

| Direction | Formats |
|---|---|
| Import | STL, 3MF, OBJ, PLY, glTF and GLB, FBX, STEP (`.step`, `.stp`), DAE, 3DS, AMF, and other formats the Assimp library reads |
| Import by drag and drop | Also SVG files and images |
| Export a scene | 3MF, STL, OBJ, GLB, FBX |
| Export selected images | PNG, JPEG, WebP |

GLB is Kelcite's own document format. A GLB written by Kelcite keeps clay, modifiers and rigs live when Kelcite opens it again.

## Set your units first

1. Open the menu at the top right and choose **Preferences**.
2. Under **Units**, set **Scene Units**: what one of the scene's numbers is (mm, cm, m or in).
3. Set **Files Without Units**: what one number is in an STL, OBJ or PLY file. Imports are read in it and exports are written in it.
4. Set **Display Units**: the unit the panels show lengths in. **Alt+U** cycles it without opening Preferences.

## Import a file

1. Drag the file onto the Kelcite window, or open the **File** menu in the Objects panel and choose **Import…** (**Ctrl+I**, or Cmd+I on a Mac).
2. Wait while the loading screen lists each step of a large import.
3. Read any notice that appears. It says what the file held that this version could not bring in.

To place an SVG on a model, drop it onto the model. It becomes a decal on that surface; dropped anywhere else, it stands on the ground. Dropping an image onto clay adds it as a displacement map. See [[Workflow-Paint-Decals-and-Texture-Maps]].

### STEP files

STEP import is an optional download, because its component is too large to ship with the app. Open **Downloads** from the download button beside the Asset Library, from the start screen or from the document list. Once downloaded, it works offline.

## Check a model's size

1. Select the model and look at the **Units** row in the Info panel. It shows the measure the model's numbers are read in, and where that measure came from.
2. If the model came in at the wrong scale, pick the unit its file was really written in. The model's numbers are reread in that unit, and the change resizes nothing in the file until you commit it.
3. Click **Commit** to multiply the model's numbers into the scene's unit.

## Export

1. Select the objects to export. With nothing selected, the whole scene is exported.
2. Open the **File** menu and choose **Export…** (**Ctrl+E**, or Cmd+E on a Mac).
3. Choose a **Format** and a **Filename**.
4. Set the format's options:
   - **Combine all objects into one file** writes one file. Off, Kelcite downloads one file per object.
   - **Compress the file** (3MF, on by default) makes the file about a seventh of the size.
   - **Include bake snapshot to maximize compatibility** (GLB) adds baked copies of clay, hair and lattices for software that cannot read Kelcite's live data.
5. Click **Export**.

STL and OBJ files are written in the **Files Without Units** setting. Every file Kelcite exports names the Kelcite version that wrote it.

## What to expect

- An OBJ export downloads its `.mtl` and texture files as separate files. The browser may ask to allow several downloads.
- 3MF and OBJ carry materials; 3MF can also carry filament assignments. See [[Workflow-Prepare-for-Printing]].

## Common problems

- **The export is refused because of clay or modifiers.** STL, 3MF and OBJ hold triangle meshes, and clay, Extrude and displacing texture maps have no triangles until they are baked. The Export dialog explains this and opens Bake on them. Bake, then export again, or hide those objects. To keep them editable, export GLB instead. See [[Workflow-Bake-an-SDF-to-a-Mesh]].
- **A model is 25.4 or 10 times too large or small.** The file's unit differs from **Files Without Units**. Fix it with the Units row, as above.
- **"Kelcite doesn't recognize this kind of file."** The format is not supported. Convert it to STL, 3MF, OBJ or GLB in another app.
- **"It is too large for the memory this browser gives Kelcite."** Try a desktop browser with more memory available, or reduce the model first in the app that made it.
- **"It was saved by a newer Kelcite than this one."** Open the Kelcite name at the top left, then **About Kelcite → Check for updates**.

More fixes are on [[Workflow-Troubleshooting]].
