# Troubleshooting

**Goal:** find the fix for a problem quickly, by its symptom or by the message Kelcite shows.

Kelcite runs entirely in your browser and keeps your files there, so most problems are about the model itself, the browser's memory, or the browser's storage. Messages in Kelcite say what went wrong and, where they can, link to the tool that fixes it.

## Before you start

- Check that you have the latest version. Click the Kelcite name at the top left to open **About**, then **Check for updates**.
- Read the notification in full. A notification about an object names it as a link: click it to select and frame the object.

## Models and tools

| Symptom or message | Cause | Fix |
|---|---|---|
| **"Mesh is not manifold. Repair it first."** | The mesh has holes, cracks or flipped faces. | Run Repair (**R**). See [[Workflow-Repair-a-Scan-for-Printing]]. |
| Repair does not open | The mesh is already manifold, or nothing is selected. | Select a mesh. If it is manifold, it needs no repair. |
| A tool's apply button is grayed out | The tool is waiting for something. | Read the status line at the top left; it says what is missing. |
| Combine does nothing | It needs a target and tools. | Select the target first, then Ctrl-click (Cmd-click on a Mac) the tools, then press **C**. |
| The view is offset or lost | The camera points away from the model. | Press **H** to reset the view, or **F** to frame the selection. |
| The panels are rearranged or missing | The panel layout was changed. | Search **Reset Panel Layout** with **Ctrl+K**. |

## Files

| Symptom or message | Cause | Fix |
|---|---|---|
| **"Kelcite doesn't recognize this kind of file."** | The format is not supported. | Convert the file to STL, 3MF, OBJ or GLB. See [[Workflow-Import-and-Export]]. |
| **"STEP import is an optional download."** | STEP support is not built into the app. | Open **Downloads**, from the button beside the Asset Library, and download STEP Import. |
| **"It is too large for the memory this browser gives Kelcite."** | The browser limits the memory a page may use. | Close other tabs, or reduce the model in the app that made it. |
| **"It was saved by a newer Kelcite than this one."** | The file uses features this version cannot read. | **About → Check for updates**, then open it again. |
| An import "holds things this version cannot read" | Part of the file uses unsupported features. | The rest was imported. The message lists what was left out. |
| The model is the wrong size | The file's unit differs from what Kelcite assumed. | Use the model's **Units** row in the Info panel, and check **Files Without Units** in Preferences. |
| Export refuses clay, Extrude or texture maps | STL, 3MF and OBJ hold only triangles. | Bake them first, or export GLB to keep them editable. See [[Workflow-Bake-an-SDF-to-a-Mesh]]. |
| An OBJ export downloads several files | OBJ keeps materials and textures in separate files. | Allow the browser to download several files. |

## Storage, privacy and offline use

- **Where are my files?** Files you edit stay on your device, in the browser's own storage. Kelcite does not collect or send any data: it has no analytics, no tracking, no login and no cloud storage. Save writes a `.glb` copy wherever you choose.
- **Clearing browser data lost my documents.** Documents live in browser storage, which clearing site data removes. Save important scenes to files as you go.
- **Does it work offline?** Yes. Kelcite is a progressive web app: once loaded, it works without a connection, and all processing happens on your computer. Chrome and other browsers also offer to install it locally. Optional downloads, such as STEP import, work offline once downloaded.
- **Who licenses the optional downloads?** Each download comes under its own licenses, which **Downloads** lists with links. Where a component's terms differ from the app's, the download waits until you accept them.

## Starting over

Opening [kelcite.app/reset](https://kelcite.app/reset) clears everything Kelcite keeps in this browser: documents, the Asset Library, optional downloads, preferences and the panel layout. Export anything you want to keep first; this cannot be undone. **Preferences → Data → Reset everything…** does the same from inside the app.

To restore only the demo, add it again from the document list; Kelcite asks before replacing an existing copy.

## Is it free?

Yes. Kelcite has no paywalls, subscriptions, tiers, "Pro" versions, tokens or ads.

## Still stuck?

Report bugs and request features in the [Kelcite Issue Tracker](https://github.com/kelnishi/kelcite-app/issues). Include your Kelcite version, from **About**, and the exact message you saw.

## Related

- [[Workflow-Getting-Started]]
- [[Workflow-Prepare-for-Printing]]
- [[Workflow-Keyboard-Shortcuts-and-Preferences]]
