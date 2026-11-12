# Loft Between Shapes

A handle that grows from a square base into a round grip, or a vase that turns from a star into a circle as it rises, changes shape along its length, which an [Extrude](Tool-Modifiers#extrude) cannot do. A **Loft** builds that solid from the outlines it passes through, so the whole body is one part instead of a stack of extrusions. The loft stays live until you [bake](Workflow-Bake-an-SDF-to-a-Mesh) it, so a section can be moved, reshaped or reordered after the body exists.

## What can be a section

| Section | Where it comes from |
|---|---|
| **Trace** | The [Trace tool](Workflow-Trace-an-SVG-to-a-Mesh), or a face group's outline traced for you |
| **SVG or text** | An imported SVG or a [Text](Workflow-Trace-an-SVG-to-a-Mesh) node |
| **Closed Wire** | A [wire](Tool-Construction-and-Rigging) with its **Closed** switch on |
| **Pin** | A [pin](Tool-Construction-and-Rigging) |
| **Face group** | A mesh's face group, whose outline Loft traces when you pick it |

The first section carries the Loft: its card is where the loft's settings live, and the body draws beside that node. The solid is a part of its own, so it exports as a separate part and Bake turns it into a mesh that moves on its own.

## Making a loft

There are three ways in, and all of them end at the same card in the Info panel.

1. **From a face group.** Right-click a face (a long press on a touch screen), or open a Materials row in the Info panel, and choose **Loft**. Loft traces the group's outline, starts a Loft on the new Trace, and waits for the destination: the card's **Add Section** is on and reads "Select target section". Click or tap a face group, Trace, closed Wire, text, SVG or Pin to add the second section. **Escape**, **Cancel** beside the status, or pressing **Add Section** again leaves the Loft with its one section. The Trace tool also offers **Loft** beside each picked group.
2. **From a selection.** Select the nodes in the order the body should pass through them, then choose **Add Loft** in the tool search (**Ctrl+K**) or in the **Add Modifier** menu. The selection becomes the sections in order.
3. **From the card.** Once a Loft exists, **Add Section** adds the next outline, whether a Trace, closed Wire, text, SVG or Pin, or a face group: click a mesh in the view, where the group under the pointer lights up, or open the list and pick a group under its mesh. The group's outline is traced, added as the next section and selected, as one undo step. A group with no outline, or one that is already the Loft's own Trace, says so.

![The demo's Loft: an orange boss lofted from a plate's traced top square to a circle, with the Loft card in the Info panel listing sections 1 and 2, each with Take-off and Strength, then Add Section, Matches, Blend, Twist and Tolerance](images/Workflow-Loft-Between-Shapes-1-loft-card.png)

The card lists the sections, each with buttons to move or remove it. A node the card names (a section, a match) is a gray chip that lights the node in the viewport when you hover it or focus it with the keyboard.

![The Loft card after choosing Loft from a face group: one section, Joined outline, Add Section highlighted with "Select target section" and a Cancel button, then Blend, Twist and Tolerance, Bake to a mesh, and the Combine into Joined plate block with Union, Difference, Bake on apply and Combine](images/Workflow-Loft-Between-Shapes-3-target-section.png)

## Shaping the walls

| Setting | Effect |
|---|---|
| **Blend** | **Ruled** runs straight from section to section; **Smooth** curves through them. |
| **Twist** | Turns each pair of sections against each other. |
| **Tolerance** | Sets how finely a curved span is cut into rings. |
| **Take-off** | The direction a section leaves along: **Auto** (the way its outline faces) or a Pin you aim. |
| **Strength** | How far a section keeps going along its take-off before the body bends toward the next one. |
| **Start** | Turns where one section's outline meets the next. |

Dragging **Twist** on a mesh of a million triangles keeps the view at 60 frames per second.

## Matching points between sections

A star lofted to a square has no obvious answer to which tip meets which corner, so the loft picks one, and it may not be the turn you want. **Matches** say which point of one section meets which point of the next.

1. Choose **+ Add match**.
2. Click a point on each section's outline in turn.
3. Press **Done**, or **Escape**, once the match has two points.

A pin on a star's tip and another on a square's corner give the body the turn between them, and a pin at 90° on the second section is a 90° twist. Pins are orange dots with their number; the match being placed, or hovered in its row, draws in magenta, and the tracks between the sections draw in blue.

- **Adjust:** a pin drags along its outline with the card open, one undo step per drag. Pins follow a section that moves, snap to the nearest point of an outline that is edited, and stay with their sections through a reorder.
- **Spans:** two or more matches on a pair of sections split both outlines into spans at the pins, and each span maps onto its partner. A span with the same number of corners on both sides pairs them in order, so a square stays square.
- **Turns:** adds whole turns that still end at the pins, for a corkscrew.
- **Set by a match:** a match fixes its pair of sections, so **Start** and **Twist** leave those pairs alone and say "Set by match 1."
- **Crossing:** matches that would cross are refused. The card names them ("Matches 2 and 3 cross on Circle") and draws red rings around their pins, and the Loft builds nothing until one moves.

![A star lofted to a square with one match: an orange pin on each section joined by a blue track, and the Loft card showing the match and "Set by match 1" on Start and "Set by the matches" on Twist](images/Workflow-Loft-Between-Shapes-2-matching-pins.png)

The demo's **Loft matching pins** stop shows a star lofted to a square with one pinned corner.

## Lofting from a mesh

A face group's outline is a Trace on the mesh's own edges, so a loft that starts there can end flush with the mesh instead of leaving a gap. The body's end closes with the mesh's own faces under the loop. **Region** chooses the smaller or the larger side of the loop.

- **A Trace off the mesh's vertices.** A Trace that lies on the surface but not on its vertices, such as a smoothed or projected one, closes on the mesh's faces cut along the Trace.
- **A Trace off the surface.** One that has left the surface closes flat, and the card says how far off it is. **Project onto surface** moves it onto the mesh.
- **A face of a platonic solid.** A face of a baked tetrahedron, octahedron, dodecahedron or icosahedron can be a section.

### Combining the loft with the mesh

A Loft on a Trace has a **Combine into** block, named for the mesh the Trace is on. It joins the body to that mesh as a **Union** (a boss or a handle) or a **Difference** (a pocket or a tunnel), when you press **Combine**. **Bake on apply** bakes the result as [Combine](Tool-Cut-and-Join) does. A line under the button says what the join did, such as "Joined at the Trace: 8 triangles of Joined plate replaced by the body."

Where the Trace is on the mesh, the join replaces the mesh's faces inside the Trace with the body and shares the Trace's vertices. The result is one closed solid with no gap or doubled wall at the Trace, and every other triangle of the mesh keeps its place, group and material. On a mesh of a million triangles, the join evaluates about four times faster than the same cut through the Boolean.

A body that cannot use the Trace joins through the ordinary Boolean, and the card says why:

- the Loft is already baked to a mesh,
- the body meets the mesh somewhere besides its Trace,
- the body lies on the other side of the surface from the operation, or
- a modifier sits ahead of the Boolean.

After an edit to the mesh, the join waits for the body to rebuild on the edited mesh and then welds again. The demo's **Loft combined** stop shows a boss joined to its plate.

## Colors and face groups on the body

A printer assigns filaments by face group, so the loft's walls divide into groups you can color.

1. On an SVG, text or Wire section, press **Tag corners for face groups**. It tags the corners where the outline turns by more than 40°, which show as orange diamonds while the Loft is selected. Press it again to clear them.
2. The walls divide into a face group between each pair of tagged corners that meet from one section to the next, so a loft from one box face to another gets four walls, plus a **Start cap** and an **End cap**. A section without tagged corners divides nothing.
3. The **Groups** section on the card lists the walls and caps and gives each its own color.

A Trace carries its corners as well: in the Trace tool, **Alt** (Option on a Mac) and a click on a vertex makes it a corner or clears it. A Trace made from a face group's outline gets a corner wherever the outline meets a different neighboring group, so a box face's outline has the box's four corners.

## Baking a loft

Select a Loft's Trace, or the body its first section lies on, and the Loft appears in the [Bake](Workflow-Bake-an-SDF-to-a-Mesh) panel. Bake turns it into a mesh and checks it (manifold, topology, weld); the body spins in the Object Browser until the check ends, and a check that fails stops the spinner and says why.

- **Combine with a body.** The Loft's chip can combine the baked mesh with the body its first section lies on, with the body its last section lies on, or with both, which merges two bodies into one solid.
- **Consume Traces** deletes the section Traces.
- **Defaults.** All three start off, and Bake remembers the last choice.
- **A Loft reached from its last section.** A Loft reached only through the body its last section lies on shows a notice naming it and saying what to select to bake it. The Loft stays live.
- **From the scene.** Right-click the Loft's body without dragging (or hold a finger on it) for **Bake to a mesh**. A host's row in the Object Browser has the same entry.

Each wall and cap becomes a material in the baked mesh, named **Wall 1**, **Wall 2**, **Start cap** or **End cap**, so [Paint](Workflow-Paint-Decals-and-Texture-Maps) and the Info panel can address it.

## Viewing a loft

- **Following the sections.** The body follows its sections as you move them. Moving a section's Trace or SVG with the Move tool, editing a Trace's points, and Undo or Redo of either redraw the body at once. Moving the part that carries a Trace and the other sections moves the body without building it again.
- **Wireframe and X-ray.** The body draws the wireframe (**Alt+W**) as meshes do. A Trace, Wire or SVG that carries a Loft shows the X-Ray toggle in the Object Browser, and **Toggle X-Ray** (**Alt+X**) reaches it; with the wireframe on as well, the body draws wires only.
- **Orbiting.** Orbiting about the point under the cursor, and the camera's re-pivot after a pan, land on the body.

## Troubleshooting

| You see | Cause and fix |
|---|---|
| "Matches 2 and 3 cross on Circle", and no body | Two matches would cross. Drag a pin along its outline until the red rings clear. |
| The end closes flat, and the card names a distance | The Trace has left the mesh's surface. **Project onto surface** moves it back. |
| **Combine into** joins through the Boolean | The card lists why: a baked Loft, a body that meets the mesh elsewhere, the wrong side of the surface, or a modifier ahead of the Boolean. |
| A group has no outline to add | The group has no closed outline, or it is already the Loft's own Trace. Pick another. |
| An older Kelcite says the scene was saved by a newer version | Scenes with a Loft, Profile clay, a closed Wire or Extrude's taper, twist and path record a newer file format. Open it at kelcite.app. |
