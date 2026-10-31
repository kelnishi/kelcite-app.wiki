# Keyboard Shortcuts and Preferences

**Goal:** learn the default keys, change them, and set the preferences that affect sizes, files and navigation.

Every tool has a single-letter key, and pressing that key again while the tool is open runs the tool's most common action, such as cycling its mode. Learning the keys of the tools you use most saves a trip to the palette for each step.

On a Mac, **Ctrl** in the tables below is **Cmd**. Kelcite treats the two as one modifier so the same bindings work on every platform.

## See and change the keys

- Press **Shift+?**, or click **?** at the bottom right, for the keyboard cheatsheet.
- Hover a tool's icon in the palette to see its key.
- **Ctrl+K** opens the search, which lists every tool with its key.
- To change a key, open the menu at the top right and choose **Keybindings**.

## Global keys

| Key | Action |
|---|---|
| **Space** | Apply the current tool (or dismiss a tool with nothing to apply) |
| **Escape** | Cancel the open tool, or clear the selection |
| **Ctrl+Z** | Undo |
| **Ctrl+Shift+Z** (Mac), **Ctrl+Y** (Windows, Linux) | Redo |
| **Ctrl+K** | Search tools and commands |
| **Ctrl+F** | Search objects in the Objects panel |
| **Ctrl+S** / **Ctrl+Shift+S** | Save / Save as |
| **Ctrl+O** | Open a file |
| **Ctrl+I** | Import a mesh |
| **Ctrl+E** | Export the selected objects |
| **Ctrl+A** | Select all objects |
| **Ctrl+C** / **Ctrl+X** / **Ctrl+V** | Copy / cut / paste |
| **Delete** or **Backspace** | Delete the selected objects |
| **Ctrl+G** / **Ctrl+Shift+G** | Group / ungroup |
| **`** (backtick) | Toggle visibility of the selection |
| **Shift+~** | Hide all unselected objects |
| **Shift+!** | Show all objects |
| **'** (apostrophe) | Cycle the selection mode (box or lasso) |
| **H** | Reset the camera view |
| **F** | Frame the selection |
| **Tab** / **Shift+Tab** | Cycle pins (forward / backward) |
| **Ctrl+Enter** | Toggle the Asset Library |
| **Shift+?** | Toggle the keyboard cheatsheet |

### View toggles

| Key | Toggles |
|---|---|
| **Alt+W** | Wireframe |
| **Alt+G** | Grid |
| **Alt+D** | Shadows |
| **Alt+L** | Measurement labels |
| **Alt+F** | Face group coloring |
| **Alt+S** | Smooth shading |
| **Alt+X** | X-ray on the selected meshes |
| **Alt+N** | All construction (pins, wires, traces) |
| **Alt+U** | Cycle display units: mm, cm, m, in |

## Tool keys

| Key | Tool | Pressing the key again |
|---|---|---|
| **Q** | Select | |
| **V** | Move | Cycles translate, rotate and scale |
| **N** | Pin | Switches to Loop mode |
| **W** | Wire | |
| **Z** | Trace | Cycles snap mode |
| **J** | Jig | Adds an item from the selected wire or pin |
| **I** | Rig | |
| **E** | Pose | |
| **S** | Split | Toggles translate and rotate |
| **C** | Combine | Cycles the boolean operation |
| **O** | Part | |
| **K** | Crack | Switches between crack lines and extraction |
| **R** | Repair | Cycles the patch strategy |
| **G** | Scribe | Adds an automatic seed |
| **P** | Paint | Toggles Fill and Brush |
| **T** | Refine | |
| **A** | Clay | Cycles the primitive type |
| **X** | Text | |
| **Y** | Hair | Cycles the mesh's Hair modifiers |
| **L** | Skeletonize | |
| **D** | Array | |
| **B** | Bake | |

### Keys inside tools

| Tool | Key | Action |
|---|---|---|
| Move | **R** | Reset the current transform component |
| Move | **W** | Toggle world or local space |
| Move | **U** | Toggle uniform scale |
| Move | **Tab** | Cycle the pivot point |
| Move, Clay | **Shift** / **Alt** while dragging | Snap to surfaces / pins |
| Pin | **Space** | Place a pin |
| Pin | **Alt+A** | Pin free faces |
| Split | **X**, **Y**, **Z** | Align the plane to an axis |
| Split | **↑** / **↓** (with Shift, ×10) | Move the plane |
| Split | `\` | Flip the plane |
| Repair | **Tab** | Patch all holes and fix normals |
| Repair | **G** | Toggle face groups for patches |
| Paint | **Tab** / **Shift+Tab** | Cycle palette colors |
| Paint | **Shift+scroll** | Resize the brush |
| Scribe | **Tab** | Place a seed by clicking |
| Scribe | `\` | Switch output between face groups and traces |
| Hair | **M** | Cycle the surface preview |
| Rig | **Enter** | End the chain being placed |
| Rig | **E** | Start a chain from the selected joint |
| Pose | **Alt+L** | Lock or unlock the joint |
| Pose | **Alt+X** | Pose both sides |
| Pose | **Alt+F** | Flip the pose |
| Pose | **Alt+R** / **Alt+G** | Clear rotation / clear root offset |
| Array | **]** / **[** | One more / one fewer copy |

## Preferences

Open the menu at the top right and choose **Preferences**. It has two tabs, **General** and **Data**.

### General

| Section | Settings |
|---|---|
| **Units** | **Scene Units**, what one of the scene's numbers is; **Files Without Units**, the unit for STL, OBJ and PLY files; **Display Units**, the unit panels show |
| **Import / Export** | **Up Axis** for STL files; **Crease Angle**, the threshold for face group detection; **Default Texture DPI** |
| **Tools** | **Paint images through a mask** |
| **Manufacturing** | **3MF filament format** (Bambu or Slic3rPE); **Auto-map filaments** |
| **Mesh Colors** | The **Palette** and **Variance** (how far colors drift from the palette) used to read a model's colors on import, with **Reset to defaults** |
| **Wireframe** | **Wireframe Color** for light and dark mode |
| **Notes and Tour** | **Flag Font Size** and **Tour Font Size** |
| **Controls** | **Trackpad Pan**; **Show camera pivot**; **Orbit about the point under the cursor**; **Re-center the pivot after panning** |
| **Effects** | Effects when deleting objects, dragging files and importing |
| **Updates** | **Notify when a new version is available**; **Check for Updates** |

### Data

The Data tab moves your setup between browsers and resets it.

- **Export settings** and **Import settings** copy keybindings, tool settings and preferences to another Kelcite as one file.
- **Tool settings**: tools reopen on the options you last chose. **Reset all tool settings** returns every tool to factory defaults, and each tool has its own reset.
- **Remember tool mode between invocations** reopens tools in the mode you left them in, such as Move's rotate.
- **Storage** shows how much this browser holds for Kelcite.
- **Reset everything…** clears documents, the Asset Library, settings and downloads from this browser. Export what you want to keep first; this cannot be undone.

## Related

- [[Workflow-Getting-Started]]
- [[Workflow-Troubleshooting]]
