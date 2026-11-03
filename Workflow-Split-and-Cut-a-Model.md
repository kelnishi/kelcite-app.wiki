# Split and Cut a Model

A model often has to be cut before it prints: to fit the print bed, to print without supports, to subtract one shape from another, or to lift a region out as its own part. Kelcite has a tool for each shape of cut. A flat cut uses Split, a cut shaped like another object uses Combine, and a cut along the model's own creases uses Crack. Parts that are already disconnected separate with Part.

| You want to | Tool | Key |
|---|---|---|
| Cut along a plane | [Split](Tool-Cut-and-Join) | **S** |
| Subtract, intersect or join shapes | [Combine](Tool-Cut-and-Join) | **C** |
| Cut along creases into capped pieces | [Crack](Tool-Surface-and-Refine) | **K** |
| Separate disconnected shells, or merge meshes | [Part](Tool-Surface-and-Refine) | **O** |

Split needs a manifold mesh and refuses one that needs repair with **"Mesh requires repair before using this tool."** A scan or download usually has to go through [[Workflow-Repair-a-Scan-for-Printing|Repair]] first.

## Cutting with a plane

Split cuts the selected model along a plane you draw, then lets you refine the plane before applying it.

1. Select the model and press **S**.
2. Drag a line across the view to set the plane.
3. Refine the plane. **X**, **Y** or **Z** aligns it to an axis. **Shift+scroll**, or **↑** and **↓**, offsets it along its normal; Shift with the arrow keys moves ten times as far, and **R** resets the offset. `\` (backslash) flips the plane, and pressing **S** again switches the gizmo between translate and rotate.
4. Check the cut loops listed under **Cuts**. Clicking a loop in the scene leaves it uncut, for a partial cut.
5. Turn on **Add centroid pin to result bodies** for a pin at the center of each piece.
6. Press **Space** to apply.

![Split on a ball, with the part above the plane in violet and the part below in orange, and the Split panel's axis, offset and Cuts settings](images/Workflow-Split-and-Cut-a-Model-1-split-plane.png)

A plane that misses the model shows **"No cuts on this plane."**, and offsetting or realigning it brings the cuts back. If every loop has been clicked off, Split shows **"No cuts selected — select at least one cut loop."** until one is clicked back on.

The model becomes an **A** piece, above the plane, and a **B** piece, below it. Both are closed, so each prints as a solid part. Each cut face carries a [[Tool-Construction-and-Rigging|pin]] — a ready attachment point for aligning the pieces or placing a connector.

![The demo's split ball as two closed pieces, A above and B below, with pins on the cut faces](images/Workflow-Split-and-Cut-a-Model-2-a-and-b.png)

On [[Workflow-Sculpt-with-Clay|clay]], Split adds a **Split Plane** modifier instead, which keeps the side the pin's up axis points to and stays editable.

## Subtracting one shape from another

Combine cuts with the shape of other objects. It reads the selection order: the model to cut comes first, and the shapes that cut it follow. When Combine finds no tools, the target was not selected first.

1. Select the model to cut.
2. Ctrl-click (Cmd-click on a Mac) the shapes that cut it.
3. Press **C** and choose **Difference**. **Union** joins, and **Intersect** keeps the shared volume.
4. Turn on **Bake on apply** to get one finished mesh. With it off, the tools stay live under a Boolean [[Tool-Modifiers|modifier]], and you can still move them.
5. Apply.

A live Boolean stays editable until [[Workflow-Bake-an-SDF-to-a-Mesh|Bake]] turns it into a fixed mesh. The demo's **Combine** stop shows a cube with a hidden sphere subtracted from it.

## Lifting a region out as a piece

Crack cuts along the folds of a single mesh, so the pieces follow the model's own shape.

1. Select a single mesh and press **K**.
2. Click a face to grow a crack line. **Crease angle** sets how sharp a fold must be to start a group.
3. Press **K** again to switch to extraction.
4. Click the [[Workflow-Paint-Decals-and-Texture-Maps|face groups]] to lift out. Each becomes a capped piece.
5. Apply.

**Cap holes** closes each cut, so Crack pieces are closed while it is on. **Curved cap** makes the cap meet the surface at its slope instead of lying flat.

## Separating or merging meshes

Part works in both directions. With one mesh selected, it splits the mesh's disconnected shells into separate meshes; with several selected, it merges them into one. You press **O** and apply. Merged meshes stay intersecting where they overlap, so overlapping volumes that should fuse need Combine's **Union** instead.
