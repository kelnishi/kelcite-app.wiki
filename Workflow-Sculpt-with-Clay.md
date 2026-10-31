# Sculpt with Clay

**Goal:** build a shape from editable clay primitives, join and cut them, and keep every parameter adjustable until you bake.

Clay is a signed-distance (SDF) shape: Kelcite computes it from a primitive and its modifiers instead of storing triangles. That is why a rounded edge or a cut stays editable after you make it. The price is that clay has no triangles until it is baked, so it must be baked before an STL, 3MF or OBJ export.

## Prerequisites

- A scene open. See [[Workflow-Getting-Started]].

## Steps

### 1. Place a primitive

1. Press **A**, or click Clay in the tool palette.
2. Pick a **Primitive Type**: **Sphere**, **Platonic**, **Cylinder** or **Polygon**. Pressing **A** again cycles through them.
   - **Platonic** offers a tetrahedron, octahedron, cube, dodecahedron and icosahedron.
   - **Polygon** sets its number of **Sides** and can be a star.
3. Click in the scene to place the clay, then drag the gizmo to position it. Hold **Shift** to snap to surfaces, or **Alt** to snap to pins.
4. Press **Space**, or click **Create**.

While Clay is open, **T** cycles the gizmo between translate, rotate and scale, and **U** toggles uniform scale.

### 2. Shape it

Select the clay and adjust its shape in the Tool panel or the Info panel.

| Control | Effect |
|---|---|
| **Round** | Softens edges and corners with a fillet radius. The clay keeps its size. |
| **Tension** | Morphs between sharp facets and a smooth sphere: −1 is spiky, 0 is flat, +1 is round. |
| **Draft** | Tapers the shape from bottom to top: 0 is straight sides, 1 is a pointed tip. |
| **Threshold** | Grows or shrinks the surface evenly. A negative value moves it inward. |

### 3. Join and cut clay

Combine sets up a live Boolean, so the tool shapes stay movable after the cut.

1. Select the target clay first.
2. Ctrl-click (Cmd-click on a Mac) the clay pieces that act as tools.
3. Press **C** to open Combine.
4. Choose **Union**, **Difference** or **Intersect**. Pressing **C** again cycles them.
5. Apply. The tools move under the target and drive a Boolean modifier on it.

A Boolean modifier's **Smooth** control blends the seam over a distance, for a filleted join instead of a sharp crease. To slice clay with a plane, use Split; on clay it adds a **Split Plane** modifier. See [[Workflow-Split-and-Cut-a-Model]].

### 4. Turn an existing mesh into clay

1. Right-click a mesh in the Objects panel and choose **Convert to Clay**.
2. Round, offset, cut, join and blend it like any other clay.

**Exact edges**, in the Info panel, keeps the mesh's sharp edges sharp.

### 5. Add surface detail

- Drop an image onto clay to raise its surface by the image's brightness (a Texture Map in displacement mode).
- Drop an SVG onto clay to project it as a decal.

See [[Workflow-Paint-Decals-and-Texture-Maps]].

### 6. Bake

When the shape is final, bake it to a mesh for printing. See [[Workflow-Bake-an-SDF-to-a-Mesh]].

## What to expect

- Every modifier on the clay is listed in the Info panel's Modifiers section, applied from top to bottom. Drag a modifier's grip to reorder it.
- Unchecking a modifier turns it off without removing it.

## Common problems

- **The export is refused.** Clay has no triangles yet. Bake it first.
- **A result changes after reordering modifiers.** Modifiers apply from top to bottom, so their order matters. Drag a modifier's grip, or focus the grip and press ↑ or ↓, to put it back.
- **Combine says the target has no meshes, or asks for tools.** Select the target first, then Ctrl-click the tools, before opening Combine.
- **Clay from an older Kelcite changed shape.** Some clay saved by earlier versions reads differently after updates. Check it before baking again.

## Related

- [[Tool-Create-and-Bake]]
- [[Tool-Modifiers]]
