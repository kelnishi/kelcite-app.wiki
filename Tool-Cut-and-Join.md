# Cut and Join Tools

The second group in the tool palette changes how many solids a model is. Split divides one model with a plane, and Combine joins, subtracts or intersects several. Both work at the [[Architecture-Geometry-Engine|manifold level]], so both produce closed solids that print, and both need a [[Workflow-Repair-a-Scan-for-Printing|manifold mesh]] to start from. [[Tool-Surface-and-Refine|Crack and Part]], in the next group, divide and separate meshes without a plane or a boolean. [[Workflow-Split-and-Cut-a-Model|Cutting a model into printable pieces]] can call on all four.

| Tool | Key | What it does |
|---|---|---|
| [Split](#split) | **S** | Cuts a model with a plane into A and B pieces |
| [Combine](#combine) | **C** | Boolean union, intersection and difference |

## Split

Split cuts along a plane and puts a [[Tool-Construction-and-Rigging|pin]] on each cut face, which marks where the pieces meet.

- Drag a line across the view to set the plane.
- **X**, **Y** and **Z** align the plane to an axis.
- **Shift+scroll**, or **↑** and **↓**, offsets it; with Shift, the arrow keys move it ten times as far. **R** resets the offset.
- `\` flips the plane. **S** switches the gizmo between translate and rotate, and **Tab** cycles its pivot.
- Click a cut loop in the scene to leave that loop uncut.
- **Add centroid pin to result bodies** adds a pin at the center of each piece.

On a mesh, Split makes an **A** piece (above the plane) and a **B** piece (below). On clay, it adds a **Split Plane** [[Tool-Modifiers|modifier]], which keeps the side the pin's up axis points to and stays editable.

## Combine

Combine is a wizard for booleans. The first selected node is the target, and the nodes added with Ctrl-click (Cmd-click on a Mac) are the tools.

| Operation | Result |
|---|---|
| **Union** | Joins the tool shapes to the target |
| **Difference** | Cuts the tool shapes out of the target |
| **Intersect** | Keeps only the volume the target shares with the tools |

- **C** cycles the operation.
- Without **Bake on apply**, the tools move under the target and drive a live Boolean modifier, so you can still move them. With it, the result becomes one mesh.
- **Consume tool meshes** deletes the tools after combining, and **Reparent tool meshes** moves them under the target as children.

A Boolean modifier's **Smooth** control rounds the seam into a blend over the distance set.
