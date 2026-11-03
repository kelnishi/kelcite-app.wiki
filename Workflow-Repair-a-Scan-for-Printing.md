# Repair a Scan for Printing

A slicer needs a closed surface to tell inside from outside. Scans and downloaded meshes usually arrive open: holes where the scanner could not see, cracks where patches failed to meet, flipped faces and loose debris. Most Kelcite tools that cut or combine also refuse a mesh that is not **manifold** — a single closed surface — so repair comes before any other edit. The work runs in three passes: close the surface, remove fragments, then reduce the triangle count, which only a manifold mesh allows.

## Closing holes and cracks

Kelcite checks a mesh when you [[Workflow-Import-and-Export|import]] it. If the mesh is not manifold, a notification says so, names the problem and links to [[Tool-Surface-and-Refine|Repair]]. Repair opens only on a mesh that is not manifold; if it does not open, or says **All meshes are already manifold**, the mesh is closed already and the next pass is removing loose pieces.

With the mesh selected, the repair goes in this order.

1. Press **R**, or click Repair in the tool palette.
2. Wait for **Mesh Analysis** to finish. The panel lists **Detected Holes**, **Detected Cracks** and **Flipped Normals**, and the scene outlines each hole in red.
3. Pick a patch strategy. Pressing **R** again cycles through them.

   | Strategy | Behavior |
   |---|---|
   | **Liepa** | Fast, triangle-efficient boundary fill |
   | **RBF** | Stable on curved surfaces, adds interior points |
   | **Star** | Simple centroid fan, fastest |
   | **Smooth** | Blends with surrounding surface normals |

4. Click a hole to patch it, or press **Tab** to patch every hole and fix normals at once (**Repair All**).
5. If the panel still lists open cracks or flipped faces, use **Weld All Cracks** and **Fix Normals**.
6. Press **Space**, or click the blue apply button, to keep the repair.

![Repair open on a box with its top missing: the panel lists the Liepa, RBF, Star and Smooth strategies and one detected hole, and the scene labels the hole](images/Workflow-Repair-a-Scan-for-Printing-1-repair-panel.png)

A patch that looks dented or bulged can be undone and redone with another strategy; RBF is the stable choice on curved surfaces, and Smooth blends the patch with the surrounding normals. **Face groups for patches** (or **G** in the tool) gives each patch its own [[Workflow-Paint-Decals-and-Texture-Maps|face group]], so you can find and recolor the patched areas later. If the repaired mesh shades oddly, **Recompute normals** in the mesh's right-click menu in the Objects panel fixes it.

A repaired mesh shows no red outlines in Repair, and the not-manifold notice no longer appears. Tools that need a closed mesh — [[Tool-Cut-and-Join|Split]], Refine and Paint among them — now accept it, and a tool that refused it with **"Mesh is not manifold. Repair it first."** opens normally.

## Removing loose pieces

Scans often carry floating fragments that would print as separate debris. [[Tool-Surface-and-Refine|Part]] (**O**, with the mesh selected) splits a mesh's disconnected shells into separate meshes, and its panel shows how many shells it found. After you apply it, each fragment is its own object, and you delete the ones you do not want.

## Reducing the triangle count

Scans are often far denser than a printer can reproduce, which makes every later step slower. **Refine** (**T**) works only on a manifold mesh, which is why it follows the repair. Its **Simplify** mode takes a **Tolerance** — the largest distance the surface may move — and a lower tolerance keeps more detail. The panel shows the triangle counts before and after, so you can compare them before applying. Simplify removes texture coordinates, so a scan's texture no longer maps onto the result.

The repaired mesh is then ready to [[Workflow-Prepare-for-Printing|prepare for printing]].
