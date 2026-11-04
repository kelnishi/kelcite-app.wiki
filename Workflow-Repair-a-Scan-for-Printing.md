# Repair a Scan for Printing

A slicer needs a closed surface to tell inside from outside. Scans and downloaded meshes usually arrive open: holes where the scanner could not see, cracks where patches failed to meet, flipped faces, fins and loose debris. Most Kelcite tools that cut or combine also refuse a mesh that is not **manifold** — a single closed surface — so repair comes before any other edit. The work runs in three passes: close the surface, remove fragments, then reduce the triangle count, which only a manifold mesh allows.

## What Repair finds

Repair sorts a mesh's defects into four kinds, each with its own fix. A row appears in the panel only when the mesh has that kind of defect.

| Row | What it lists | Fix |
|---|---|---|
| **Detected Holes** | Openings in the surface, each outlined in red in the scene | Patch each hole, or **Repair All** |
| **Detected Cracks** | Seams where the surface's edges lie together without being joined | **Weld All Cracks** |
| **Flipped Normals** | Faces wound inside out | **Fix Normals** |
| **Fins and Duplicate Faces** | The faces left over where three or more faces share an edge: a **fin**, a face sticking out from such an edge, or a face stored twice | **Remove fins and duplicate faces** |

A fin's open edges count toward its own row, not as a hole. Flipped faces are found part by part, so the inner wall of a hollow part, which faces into its cavity, is not reported as flipped. A part with a small hole that is wound wholly inside out is reported as flipped. A sheet, or a part open across a quarter of its surface or more, is left as it is wound.

## The not-manifold notice

Kelcite checks a mesh when you [import](Workflow-Import-and-Export) it, and never changes it on its own. If the mesh is not manifold, a notification names the mesh as a link and counts its defects, among them open edges, edges shared by three or more faces and pinched corners. The counts match the Repair panel's.

When the mesh has fins, duplicate faces or faces wound against their neighbors, the notice offers **Repair now**. It removes the extra faces and winds every face outward, in one step you can undo. It does not patch holes, which need the Repair tool. A rigged mesh does not get the offer, since its weights belong to its vertices as they are.

## Closing holes and cracks

Repair opens only on a mesh that is not manifold. If it does not open, or says **All meshes are already manifold**, the mesh is closed already and the next pass is removing loose pieces.

With the mesh selected, the repair goes in this order.

1. Press **R**, or click [Repair](Tool-Surface-and-Refine) in the tool palette.
2. Wait for **Mesh Analysis** to finish. The status line at the top left counts the defects, as in **1 Hole · 2 Flipped**, and the panel lists each kind under its own row.
3. Pick a patch strategy. Pressing **R** again cycles through them.

   | Strategy | Behavior |
   |---|---|
   | **Liepa** | Fast, triangle-efficient boundary fill |
   | **RBF** | Stable on curved surfaces, adds interior points |
   | **Star** | Simple centroid fan, fastest |
   | **Smooth** | Blends with surrounding surface normals |

4. Click a hole to patch it, or press **Tab** to patch every hole, fix normals and remove fins and duplicate faces at once (**Repair All**).
5. If the panel still lists cracks, flipped faces, or fins and duplicate faces, use **Weld All Cracks**, **Fix Normals** and **Remove fins and duplicate faces**.
6. Press **Space**, or click the blue apply button, to keep the repair.

![Repair open on a box with its top missing and a fin on one edge: the panel lists the Liepa, RBF, Star and Smooth strategies, one detected hole, and one fin or duplicate face with its remove button, and the scene labels the hole](images/Workflow-Repair-a-Scan-for-Printing-1-repair-panel.png)

Accepting a repair winds every face as its neighbors are, and turns each separate part outward on its own. Each patch is wound to match the triangles around it. A patch that looks dented or bulged can be undone and redone with another strategy; RBF is the stable choice on curved surfaces, and Smooth blends the patch with the surrounding normals.

Repair keeps what the mesh carried on the faces it keeps: texture coordinates, vertex colors, [face groups](Workflow-Paint-Decals-and-Texture-Maps) and their materials. **Face groups for patches** (or **G** in the tool) gives each patch a face group of its own, numbered after the mesh's existing groups, so you can find and recolor the patched areas later. If the repaired mesh shades oddly, **Recompute normals** in the mesh's right-click menu in the Objects panel fixes it.

A repaired mesh shows no red outlines in Repair, and the not-manifold notice no longer appears. Tools that need a closed mesh — [Split](Tool-Cut-and-Join), Refine and Paint among them — accept it, and a tool that refused it with **"Mesh is not manifold. Repair it first."** opens normally.

## Removing loose pieces

Scans often carry floating fragments that would print as separate debris. [Part](Tool-Surface-and-Refine) (**O**, with the mesh selected) splits a mesh into separate meshes, and its panel shows how many parts it found. Shells that touch only at a corner, along an edge or across a face count as separate parts, and so does a fin standing off a solid. After you apply it, each fragment is its own object, and you delete the ones you do not want.

## Reducing the triangle count

Scans are often far denser than a printer can reproduce, which makes every later step slower. **Refine** (**T**) works only on a manifold mesh, which is why it follows the repair. Its **Simplify** mode takes a **Tolerance** — the largest distance the surface may move — and a lower tolerance keeps more detail. The panel shows the triangle counts before and after, so you can compare them before applying. Simplify removes texture coordinates, so a scan's texture no longer maps onto the result.

When Refine cannot simplify a mesh — one that is not a closed solid, or when memory runs out — the panel shows the reason under its options. Accepting then leaves the mesh as it was, with an alert that links to the mesh and gives the reason.

The repaired mesh is then ready to [prepare for printing](Workflow-Prepare-for-Printing).
