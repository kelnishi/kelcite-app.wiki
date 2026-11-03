# Import and Export

A model's size depends on what one number in its file means. Some formats say (3MF, STEP), and some do not (STL, OBJ, PLY). Kelcite reads each file in the [[Architecture-Units-and-Files|unit it declares]], or in a unit you set for files without one, so an imported part lands at its real size.

## Formats

| Direction | Formats |
|---|---|
| Import | STL, 3MF, OBJ, PLY, glTF and GLB, FBX, STEP (`.step`, `.stp`), DAE, 3DS, AMF, and other formats the Assimp library reads |
| Import by drag and drop | Also SVG files and images |
| Export a scene | 3MF, STL, OBJ, GLB, FBX |
| Export selected images | PNG, JPEG, WebP |

GLB is Kelcite's own document format. A GLB written by Kelcite keeps [[Workflow-Sculpt-with-Clay|clay]], [[Tool-Modifiers|modifiers]] and [[Workflow-Rig-and-Pose-a-Character|rigs]] live when Kelcite opens it again.

STEP import is an optional download, because its component is too large to ship with the app. You open **Downloads** from the download button beside the Asset Library, from the start screen or from the document list. Once downloaded, it works offline.

## Units

The unit settings decide how every later import and export is read and written, so they are worth setting before the first import. They live under **Units** in **Preferences**, which the menu at the top right opens.

| Setting | What it says |
|---|---|
| **Scene Units** | What one of the scene's numbers is (mm, cm, m or in) |
| **Files Without Units** | What one number is in an STL, OBJ or PLY file — imports are read in it and exports are written in it |
| **Display Units** | The unit the panels show lengths in; **Alt+U** cycles it without opening Preferences |

## Importing

You import by dragging a file onto the Kelcite window, or by choosing **Import…** from the **File** menu in the Objects panel (**Ctrl+I**, or Cmd+I on a Mac). During a large import, the loading screen lists each step as it runs. A notice appears afterward if the file held anything this version could not bring in, and it says what.

![The File menu in the Objects panel, with New Scene, Load Scene, Open, Save, Save As, Import and Export](images/Workflow-Import-and-Export-1-file-menu.png)

Dropping a file onto a model changes what it becomes. An SVG dropped onto a model becomes a [[Workflow-Paint-Decals-and-Texture-Maps|decal]] on that surface; dropped anywhere else, it stands on the ground. An image dropped onto clay becomes a displacement map.

## Checking a model's size

Each model carries a **measure** — the unit its numbers are read in — and the **Units** row in the Info panel shows it, with where that measure came from. When a model comes in at the wrong scale (typically 25.4 or 10 times too large or small, because the file's unit differs from **Files Without Units**), you pick the unit its file was really written in. Kelcite rereads the model's numbers in that unit and resizes nothing until you commit. **Commit** then multiplies the model's numbers into the scene's unit.

![The Info panel's Transform section for a mesh, with its Units row set to mm, from Preferences](images/Workflow-Import-and-Export-2-units-row.png)

## Exporting

Export writes the selection, or the whole scene when nothing is selected. You choose **Export…** from the **File** menu (**Ctrl+E**, or Cmd+E on a Mac), pick a **Format** and a **Filename**, set the format's options and click **Export**.

| Option | Effect |
|---|---|
| **Combine all objects into one file** | Writes one file; off, Kelcite downloads one file per object |
| **Compress the file** | 3MF only, on by default; makes the file about a seventh of the size |
| **Include bake snapshot to maximize compatibility** | GLB only; adds baked copies of clay, hair and lattices for software that cannot read Kelcite's live data |

STL and OBJ files are written in the **Files Without Units** setting. Every file Kelcite exports names the Kelcite version that wrote it. An OBJ export downloads its `.mtl` and texture files as separate files, so the browser may ask to allow several downloads. 3MF and OBJ carry materials, and 3MF can also carry [[Workflow-Prepare-for-Printing|filament assignments]].

STL, 3MF and OBJ hold triangle meshes, while clay, Extrude and displacing texture maps have no triangles until they are [[Workflow-Bake-an-SDF-to-a-Mesh|baked]]. The Export dialog refuses them, explains why and opens Bake on them. You can bake and export again, hide those objects, or export GLB to keep them editable.

## When an import or export fails

| Message or symptom | Cause and fix |
|---|---|
| **"Kelcite doesn't recognize this kind of file."** | The format is not supported. Convert it to STL, 3MF, OBJ or GLB in another app. |
| **"It is too large for the memory this browser gives Kelcite."** | Try a desktop browser with more memory available, or reduce the model first in the app that made it. |
| **"It was saved by a newer Kelcite than this one."** | Open the Kelcite name at the top left, then **About Kelcite → Check for updates**. |
