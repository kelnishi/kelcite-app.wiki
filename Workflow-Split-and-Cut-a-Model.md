# Split and Cut a Model

**Goal:** cut a model into pieces that fit the print bed or print without supports, subtract one shape from another, or lift a region out as its own part.

Kelcite has several ways to cut, each suited to a different shape of cut. A flat cut uses Split. A cut shaped like another object uses Combine. A cut along the model's own creases uses Crack. Separating parts that are already disconnected uses Part.

| You want to | Tool | Key |
|---|---|---|
| Cut along a plane | Split | **S** |
| Subtract, intersect or join shapes | Combine | **C** |
| Cut along creases into capped pieces | Crack | **K** |
| Separate disconnected shells, or merge meshes | Part | **O** |

## Prerequisites

- A manifold mesh. Split refuses a mesh that needs repair; see [[Workflow-Repair-a-Scan-for-Printing]].

## Cut with a plane (Split)

1. Select the model and press **S**.
2. Drag a line across the view to set the plane.
3. Refine the plane:
   - **X**, **Y** or **Z** aligns it to an axis.
   - **Shift+scroll**, or **↑** and **↓**, offsets it along its normal. Shift with the arrow keys moves ten times as far, and **R** resets the offset.
   - `\` (backslash) flips the plane, and pressing **S** again switches the gizmo between translate and rotate.
4. Check the cut loops listed under **Cuts**. Click a loop in the scene to leave it uncut, for a partial cut.
5. Turn on **Add centroid pin to result bodies** if you want a pin at the center of each piece.
6. Press **Space** to apply.

The model becomes an **A** piece, above the plane, and a **B** piece, below it. Each cut face carries a pin, which is a ready attachment point for aligning the pieces or placing a connector.

On clay, Split adds a **Split Plane** modifier instead, which keeps the side the pin's up axis points to and stays editable.

## Subtract one shape from another (Combine)

1. Select the model to cut.
2. Ctrl-click (Cmd-click on a Mac) the shapes that cut it.
3. Press **C** and choose **Difference**. **Union** joins and **Intersect** keeps the shared volume.
4. Turn on **Bake on apply** to get one finished mesh. Off, the tools stay live under a Boolean modifier, and you can still move them.
5. Apply.

The demo's **Combine** stop shows a cube with a hidden sphere subtracted from it.

## Lift a region out as a piece (Crack)

1. Select a single mesh and press **K**.
2. Click a face to grow a crack line. **Crease angle** sets how sharp a fold must be to start a group.
3. Press **K** again to switch to extraction.
4. Click the face groups to lift out. Each becomes a capped piece.
5. Apply.

**Cap holes** closes each cut. **Curved cap** makes the cap meet the surface at its slope instead of lying flat.

## Separate or merge meshes (Part)

1. Select one mesh to split its disconnected shells into separate meshes, or several meshes to merge them into one.
2. Press **O** and apply.

Merged meshes stay intersecting where they overlap. To fuse overlapping volumes, use Combine's **Union** instead.

## What to expect

- Split pieces are closed, and so are Crack pieces while **Cap holes** is on, so each prints as a solid part.
- Combine without **Bake on apply** leaves a live Boolean modifier. Bake turns it into a fixed mesh when the shapes are final.

## Common problems

- **"Mesh requires repair before using this tool."** Repair the mesh first.
- **"No cuts on this plane."** The plane misses the model. Offset it or align it again.
- **"No cuts selected — select at least one cut loop."** Every loop was clicked off. Click one back on.
- **Combine has no tools.** Select the target first, then Ctrl-click the tools, before pressing **C**.

## Related

- [[Tool-Cut-and-Join]]
- [[Workflow-Prepare-for-Printing]]
