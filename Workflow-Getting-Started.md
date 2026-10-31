# Getting Started

**Goal:** open Kelcite, tour the demo scene, and learn to move the view, select objects and run a tool.

Kelcite runs in the browser at [kelcite.app](https://kelcite.app) and needs no installation or account. Everything it does happens on your computer, and your files stay in your browser's storage. Once the page has loaded, it also works offline.

## Prerequisites

- A desktop browser. A mouse with a middle button or wheel makes navigation easiest.

## Open the demo tour

The demo scene is a tour of every tool, with a model for each one. It is the fastest way to see what Kelcite does before you bring in your own files.

1. Open [kelcite.app](https://kelcite.app).
2. On the start screen, click **Click here to open the demo scene to learn more about Kelcite…** at the bottom right. From the document list, the same link reads **Open the tour**.
3. Use the arrows in the tour overlay to step between stops. Each stop frames a model, selects it and shows a caption.
4. To jump to a stop, click the demo icon on a flag over the scene.

The tour's Interface stops point out where the file, settings, help, search, view, panel and library controls are.

## Move the view

| Action | Mouse |
|---|---|
| Orbit | Right-drag |
| Pan | Middle-drag |
| Zoom | Mouse wheel |
| Reset the view | **H**, or the Home button |
| Frame the selection | **F**, or the target button |

The view cube turns the camera to look at one side. While you orbit or zoom, a diamond marks the point the view turns about. **Preferences → Controls** holds the options for this pivot and **Trackpad Pan** for two-finger panning; see [[Workflow-Keyboard-Shortcuts-and-Preferences]].

## Find your way around the panels

| Panel | What it shows |
|---|---|
| **Objects** | The scene as a tree. Its **File** menu creates, opens, saves, imports and exports. |
| **Info** | The selection: its notes, transform and modifiers. |
| **Tool** | The controls of the tool that is open. |

The tool palette sits at the top left. Hovering over a tool's icon shows what the tool does, with a picture and its key. The **?** at the bottom right lists the keyboard shortcuts. The menu at the top right opens **Preferences**, **Keybindings** and **About**.

## Select objects

1. Click an object in the scene or in the Objects panel to select it.
2. Shift-click, or Ctrl-click (Cmd-click on a Mac), to add or remove an object.
3. Drag with the left button across the scene to draw a selection band. **'** (apostrophe) switches the band between a box and a lasso. Hold Shift to add to the selection, or Alt to take from it.
4. Press **Escape** to clear the selection. While a tool is open, Escape cancels the tool first.

In a large scene, press **Ctrl+F** (Cmd+F on a Mac) to search the Objects panel by name. The arrow keys move through the matches, and Enter selects the match and frames it.

## Run a tool

Most tools preview their change before it is applied, so you can adjust a result before it touches your model.

1. Select the object the tool should work on. Some tools treat the first object you selected as the target.
2. Open the tool from the palette, or press its key. **Ctrl+K** (Cmd+K on a Mac) searches tools and commands by name or by what they do.
3. Adjust the result in the Tool panel or directly in the scene. The status line at the top left says what the tool expects next.
4. Press **Space**, or click the blue button beside the status line, to apply. The button names what the tool does, such as **Apply**, **Bake** or **Create**. **Cancel** leaves without changes.

Tools that have nothing to apply, such as Move and Pin, show **Dismiss** instead.

## What to expect

- **Ctrl+Z** undoes, and **Ctrl+Shift+Z** (Mac) or **Ctrl+Y** (Windows and Linux) redoes.
- Kelcite keeps your documents in this browser. Save, in the File menu, also writes the scene to a `.glb` file, which is Kelcite's own document format.

## Common problems

- **A tool's icon does nothing.** Some tools need a particular selection. Repair, for example, opens only on a mesh that is not manifold. The status line says what is missing.
- **The panels are in the wrong place.** Search for **Reset Panel Layout** with Ctrl+K.

## Next steps

- [[Workflow-Import-and-Export]]
- [[Workflow-Prepare-for-Printing]]
- [[Tool-Construction-and-Rigging]], [[Tool-Cut-and-Join]], [[Tool-Surface-and-Refine]], [[Tool-Create-and-Bake]]
