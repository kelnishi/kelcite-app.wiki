# Bake an SDF to a Mesh

**Goal:** convert clay and live modifiers into an ordinary triangle mesh that a slicer can read.

Clay, Extrude, displacement, decals, hair, lattices and arrays are all live: Kelcite recomputes them from their settings, and none of them has triangles yet. A print file holds only triangles, so the last step before exporting for print is to bake. Baking trades editability for a fixed mesh, so do it once the shape is final, or keep an unbaked copy.

## Prerequisites

- Clay, or a mesh with live modifiers, in the scene. See [[Workflow-Sculpt-with-Clay]].

## Steps

1. Select the objects to bake.
2. Press **B**, or click Bake in the tool palette.
3. Read the cards in the Tool panel. Each operation that will be baked has its own card, settings and preview.
4. On the **SDF to Mesh** card for clay, choose a **Method**:

   | Method | Description |
   |---|---|
   | **Dual Contouring** | Best all-around quality, sharp features and smooth curves |
   | **Surface Nets** | Smooth meshes, fast and simple |
   | **Marching Cubes** | Classic approach, uniform voxel grid |

5. Choose a **Size**:
   - **Cell size** sets the largest cell the mesh may have. A smaller cell gives more detail and more triangles.
   - **Target triangles** sets the most triangles the mesh may have. Bake meshes the clay a few times to find the cell size that comes closest without going over, and shows the count and cell it reached.
6. Set **Detail** if the clay carries displaced relief. Where the relief varies by more than this across a cell, the cell is split, up to two levels finer. At 0 the mesh is even.
7. Turn on any clean-up passes the card offers, such as **Smooth**, **Relax**, **Decimate**, **Crease** or **Sharpen**. Hover each for what it does.
8. Check the preview. A purple grid shows the volume being meshed.
9. Press **Space**, or click **Bake**.

## What to expect

- Each clay node is replaced by a mesh. The demo's **Bake** stop shows a clay shape next to its baked mesh of 19,276 triangles.
- Clay color maps become vertex colors.
- An SVG decal becomes face groups shaped like the SVG. A decal drawn from an image stays a decal.
- Hair becomes separate meshes of strands; the surface it grows from is unchanged.
- A lattice replaces its body with the strut mesh.
- A posed rig keeps its pose as an ordinary mesh.
- An array becomes one node per copy, in a group where the original stood.

With every modifier turned off, baking clay that came from **Convert to Clay** returns the original mesh.

## Common problems

- **"No bakeable operations on selection."** The selection holds nothing live. Select the clay or the mesh that carries the modifiers.
- **The baked mesh has too many triangles.** Use **Target triangles**, raise **Cell size**, or simplify afterward with Refine (**T**).
- **Fine relief came out blocky or folded.** Lower the cell size or raise **Detail**. For a displacement map, leave the map's **Detail filter** on.
- **"No cell size gave N triangles or fewer."** The target is below what the shape can be meshed with. Raise the target.
- **Bake did not include a hair modifier.** A hair that produces no strands, because it has no wall or no strand reaches one, is left in place. See [[Workflow-Hair-and-Strands]].

## Related

- [[Workflow-Prepare-for-Printing]]
- [[Tool-Create-and-Bake]]
