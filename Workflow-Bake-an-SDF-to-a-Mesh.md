# Bake an SDF to a Mesh

A print file holds only triangles, and much of what Kelcite edits has none yet. [[Workflow-Sculpt-with-Clay|Clay]], Extrude, displacement, decals, hair, lattices and arrays are all live: Kelcite [[Architecture-Geometry-Engine|recomputes them from their settings]] each time they change. **Baking** turns them into an ordinary triangle mesh that a slicer can read. It trades editability for a fixed mesh, so it belongs at the end, once the shape is final — or on a copy, with the unbaked original kept.

## Running Bake

Bake works on the selection: the clay, or the mesh that carries live [[Tool-Modifiers|modifiers]]. Its Tool panel shows one card for each operation that will be baked, each with its own settings and preview, and the clay's card is **SDF to Mesh**.

1. Select the objects to bake.
2. Press **B**, or click [[Tool-Create-and-Bake|Bake]] in the tool palette.
3. On the **SDF to Mesh** card, choose a **Method**. Its buttons carry the method's initials, and hovering one shows the full name:

   | Button | Method | Description |
   |---|---|---|
   | **DC** | Dual Contouring | Best all-around quality, sharp features and smooth curves |
   | **SN** | Surface Nets | Smooth meshes, fast and simple |
   | **MC** | Marching Cubes | Classic approach, uniform voxel grid |

4. Choose a **Size**. **Cell size** sets the largest cell the mesh may have, and a smaller cell gives more detail and more triangles. **Target triangles** sets the most triangles the mesh may have instead; Bake meshes the clay a few times to find the cell size that comes closest without going over, and shows the count and cell it reached.
5. Set **Detail** if the clay carries displaced relief. Where the relief varies by more than this across a cell, the cell is split, up to two levels finer. At 0 the mesh is even.
6. Turn on any clean-up passes the card offers, such as **Smooth**, **Relax**, **Decimate**, **Crease** or **Sharpen**. Hovering each shows what it does.
7. Check the preview, where a purple grid shows the volume being meshed.
8. Press **Space**, or click **Bake**.

![Bake open on a clay shape: the SDF to Mesh card with Method, Size, Cell and the Refine passes, and a wireframe preview of the mesh](images/Workflow-Bake-an-SDF-to-a-Mesh-1-bake-panel.png)

A selection with nothing live gives **"No bakeable operations on selection."** A target below what the shape can be meshed with gives **"No cell size gave N triangles or fewer."**, and raising the target clears it.

## What each live object becomes

Each clay node is replaced by a mesh. The demo's **Bake** stop shows a clay shape next to its baked mesh of 19,276 triangles. With every modifier turned off, baking clay that came from **Convert to Clay** returns the original mesh.

| Live object | After baking |
|---|---|
| Clay color map | Vertex colors |
| SVG decal | [Face groups](Workflow-Paint-Decals-and-Texture-Maps) shaped like the SVG |
| Decal drawn from an image | Stays a decal |
| [Hair](Workflow-Hair-and-Strands) | Separate meshes of strands; the surface it grows from is unchanged |
| Lattice | The strut mesh replaces its body |
| Posed [rig](Workflow-Rig-and-Pose-a-Character) | An ordinary mesh that keeps the pose |
| Array | One node per copy, in a group where the original stood |

A hair that produces no strands — because it has no wall, or no strand reaches one — is left in place rather than baked.

## Tuning the result

Cell size and **Detail** set the baked mesh's resolution. A baked mesh with too many triangles calls for **Target triangles**, a larger **Cell size**, or simplifying afterward with [[Tool-Surface-and-Refine|Refine]] (**T**). Fine relief that came out blocky or folded calls for a smaller cell size or a higher **Detail**; for a displacement map, the map's **Detail filter** should stay on.
