# Repair a Scan for Printing

**Goal:** turn a scanned or downloaded mesh with holes, cracks and stray pieces into one closed (manifold) mesh that slices cleanly.

A slicer needs a closed surface to tell inside from outside. Scans usually arrive open: holes where the scanner could not see, cracks where patches failed to meet, flipped faces and loose debris. Most Kelcite tools that cut or combine also refuse a mesh that is not manifold, so repair comes first.

## Prerequisites

- The scan imported into a scene. See [[Workflow-Import-and-Export]].

## Steps

### 1. Find out whether the mesh needs repair

1. Import the scan. If it is not manifold, a notification says so and names the problem, with a link to Repair.
2. Select the mesh.

The Repair tool opens only on a mesh that is not manifold. If it does not open, or says **All meshes are already manifold**, the mesh is closed already; skip to step 3.

### 2. Close holes and cracks

1. Press **R**, or click Repair in the tool palette.
2. Wait for **Mesh Analysis** to finish. The panel lists **Detected Holes**, **Detected Cracks** and **Flipped Normals**.
3. Look at the scene. Each hole is outlined in red.
4. Pick a patch strategy. Pressing **R** again cycles through them.

   | Strategy | Behavior |
   |---|---|
   | **Liepa** | Fast, triangle-efficient boundary fill |
   | **RBF** | Stable on curved surfaces, adds interior points |
   | **Star** | Simple centroid fan, fastest |
   | **Smooth** | Blends with surrounding surface normals |

5. Click a hole to patch it, or press **Tab** to patch every hole and fix normals at once (**Repair All**).
6. Use **Weld All Cracks** for open cracks and **Fix Normals** for flipped faces, if the panel still lists them.
7. Press **Space**, or click the blue apply button, to keep the repair.

Turn on **Face groups for patches** (or press **G** in the tool) to give each patch its own face group, so you can find and recolor the patched areas later.

### 3. Remove loose pieces

Scans often carry floating fragments that would print as separate debris.

1. Select the mesh and press **O** to open Part.
2. Part splits the mesh's disconnected shells into separate meshes. The panel shows how many shells it found.
3. Apply, then delete the fragments you do not want.

### 4. Reduce the triangle count

Scans are often far denser than a printer can reproduce, which makes every later step slower.

1. Select the mesh and press **T** to open Refine.
2. Choose **Simplify** and set **Tolerance**, the largest distance the surface may move. Lower keeps more detail.
3. Compare the triangle counts before and after in the panel, then apply.

Refine works only on a manifold mesh, so this step follows the repair. Simplify removes texture coordinates, so a scan's texture no longer maps onto it afterward.

## What to expect

- A repaired mesh has no red outlines in the Repair tool, and the not-manifold notice no longer appears.
- Tools that need a closed mesh, such as Split, Refine and Paint, now accept it.

## Common problems

- **"Mesh is not manifold. Repair it first."** Another tool refused the mesh. Run Repair as above, then reopen the tool.
- **A patch looks dented or bulged.** Undo it and try another strategy. RBF is the stable choice on curved surfaces, and Smooth blends the patch with the surrounding normals.
- **The repaired mesh shades oddly.** Right-click the mesh in the Objects panel and choose **Recompute normals**.

## Related

- [[Workflow-Prepare-for-Printing]]
- [[Tool-Surface-and-Refine]]
