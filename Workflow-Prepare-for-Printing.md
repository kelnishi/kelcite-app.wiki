# Prepare for Printing

**Goal:** check a model and write a file your slicer will accept: the right size, closed, fully baked, and with its colors mapped to filaments.

Most failed prints from an edited model trace back to a few causes: the wrong unit, an open surface, live geometry that never reached the file, or more triangles than the slicer can handle. This page is a checklist in the order those problems are cheapest to fix. Overhangs, supports and wall thickness are left to your slicer, which knows your printer.

## Prerequisites

- The model in a scene. See [[Workflow-Import-and-Export]].

## Checklist

### 1. Check the size

1. Press **Alt+L** to show measurement labels on the model.
2. Select the model and check the **Units** row in the Info panel. If the model came in at the wrong scale, read it in the right unit and click **Commit**. See [[Workflow-Import-and-Export]].
3. Confirm **Files Without Units**, under **Preferences → Units**, matches what your slicer expects for STL files. Most slicers read STL in millimeters.

### 2. Make it manifold

A notification says when a mesh is not manifold, with a link to Repair. Fix every mesh it names before going further, since cutting and painting tools refuse open meshes. See [[Workflow-Repair-a-Scan-for-Printing]].

### 3. Fit it on the bed

If the model is larger than the bed, or would need heavy supports, cut it with Split (**S**). Each cut face gets a pin, which marks where the pieces meet. See [[Workflow-Split-and-Cut-a-Model]].

### 4. Decide what is one part

- To print touching shapes as one solid, join them with Combine's **Union** (**C**).
- To print loose pieces separately, separate them with Part (**O**).
- Meshes merged with Part stay intersecting where they overlap. Most slicers merge such overlaps on their own.

### 5. Bake everything live

Clay, Extrude, displacement, hair, lattices and arrays have no triangles until baked. Select them and press **B**. See [[Workflow-Bake-an-SDF-to-a-Mesh]].

The Export dialog refuses STL, 3MF and OBJ while any of these are visible and unbaked, and opens Bake on them for you.

### 6. Keep the triangle count reasonable

A mesh denser than the printer's resolution slows the slicer without adding detail. Select the mesh, press **T**, choose **Simplify**, and set **Tolerance**, the largest distance the surface may move.

### 7. Map colors to filaments

For a multi-material print, each material of the mesh becomes a filament assignment in the 3MF file.

1. Open the **Setup** panel and find **Filament Profiles**.
2. Click **Add filament** for each filament you will load, or use **Auto setup** to generate profiles from your scene and map its materials to them. Its **Mapping strategy** can be **Closest color match**.
3. To have new materials, such as the face groups a bake creates, take the closest-colored filament as they appear, turn on **Auto-map filaments** under **Preferences → Manufacturing**.
4. In **Preferences → Manufacturing**, set **3MF filament format** to match your slicer: **Bambu** or **Slic3rPE**.

### 8. Export

1. Open the **File** menu in the Objects panel and choose **Export…**.
2. Choose **3MF** to keep materials and filament assignments, or **STL** for a plain single-color mesh.
3. Leave **Compress the file** on for 3MF; the file is about a seventh of the size.
4. Click **Export**.

## What to expect

- A 3MF opens in the slicer with its parts, materials and filament slots.
- An STL holds geometry only, written in the **Files Without Units** unit.

## Common problems

- **The part is tiny or huge in the slicer.** The file unit and the slicer disagree. Check **Files Without Units** and the model's **Units** row.
- **"This file cannot be exported: STL can't hold clay."** Bake the clay first, or hide it to export the rest.
- **"No filament profiles available."** Click the notice to open Setup at Filament Profiles, then add profiles.
- **Auto-map is incomplete.** There are more material colors than filament profiles. Add profiles until every color is covered.
- **The slicer reports open edges.** A mesh was exported without repair. Run Repair and export again.

## Related

- [[Workflow-Troubleshooting]]
