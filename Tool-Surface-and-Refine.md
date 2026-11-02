# Surface and Refine Tools

The third and fourth groups in the tool palette work on a mesh's own triangles. They separate shells, close holes, divide the surface into regions, color those regions, and rebuild the triangles themselves. **Face groups** — sets of triangles that each carry one material — tie them together: Crack, Scribe and Paint make face groups, and [[Workflow-Prepare-for-Printing|printing]], [[Workflow-Hair-and-Strands|Hair]] and the face-group [[Tool-Modifiers|modifiers]] read them. **Alt+F** shows face group coloring in the view.

| Tool | Key | What it does |
|---|---|---|
| [Part](#part) | **O** | Separates disconnected shells, or merges meshes |
| [Crack](#crack) | **K** | Divides a surface along crack lines and lifts out capped pieces |
| [Repair](#repair) | **R** | Makes a mesh manifold |
| [Scribe](#scribe) | **G** | Segments a surface into regions from its shape |
| [Paint](#paint) | **P** | Paints face groups, or the pixels of a BitCanvas |
| [Refine](#refine) | **T** | Simplifies, subdivides or hulls a mesh |

## Part

Part separates or joins meshes at the polygon level, without a boolean. On one mesh, it splits the disconnected shells into separate meshes, in a group. On several, it merges them into one mesh, and overlapping volumes stay intersecting.

## Crack

Crack divides a surface into face groups along crack lines, and extracts chosen groups as capped pieces.

- Click a face to grow a crack line. **Crease angle** sets how sharp a fold must be to divide the surface.
- **Bite radius** sets how far a crack keeps its heading before it turns, so a larger radius makes straighter cracks. Hold **Shift** to paint a guide that steers the crack.
- Select a crack to see its control points. Drag a point to move it, click the crack to add one, and press **Delete** to remove the selected one.
- Press **K** to switch to extraction, then click the groups to separate.
- **Cap holes** closes each cut, and **Curved cap** makes the cap follow the surface's slope.

## Repair

Cutting, painting and printing all need a closed surface. Repair patches holes, welds open cracks and reorients flipped faces — the fixes a [[Workflow-Repair-a-Scan-for-Printing|scan needs before printing]]. It opens only on a mesh that is not manifold.

- Holes are outlined in red; click one to patch it.
- **R** cycles the patch strategy: **Liepa**, **RBF**, **Star** or **Smooth**.
- **Tab** patches every hole and fixes normals (**Repair All**).

## Scribe

Scribe segments a surface into clean, separable regions from its shape, without painting.

- After the shape analysis, seeds set the regions. **G** adds a seed automatically, and **Tab** places one by click.
- **Shift+scroll** over a region adjusts its bias.
- `\` switches the output between face groups and boundary traces.
- Apply with **Paint**, or **Space**.

## Paint

Paint assigns face groups triangle by triangle, for marking surface features and keeping their edges.

- **Fill** floods a region bounded by traces and face-group borders. **Brush** paints under a sphere, sized with **Shift+scroll**. **P** switches between them.
- **Tab** cycles the palette, and **Shift** with the **+** key adds a color.
- On a BitCanvas, Paint paints pixels: click paints, Shift-click erases and Alt-click picks a color. With **Unproject** on, it paints the canvas where it lies on a body.

Smooth region borders come from a [[Tool-Construction-and-Rigging|trace]] drawn first, which Fill then stops at. Paint is one way of [[Workflow-Paint-Decals-and-Texture-Maps|coloring a model]], alongside decals and texture maps.

## Refine

Refine rebuilds a mesh's triangles at the manifold level. The panel shows the triangle count before and after.

| Operation | What it does |
|---|---|
| **Simplify** | Reduces the triangle count within a **Tolerance**, the largest surface deviation allowed |
| **Refine** | Subdivides, keeping edges sharper than **Sharp angle** |
| **Hull** | Replaces the mesh with its convex hull |

Simplify and Hull remove texture coordinates. The demo's **Refine** stop shows a ball going from 12,096 to 1,284 triangles.
